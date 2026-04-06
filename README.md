# StockFlow – Engineering Case Study

**B2B Inventory Management Platform**  
Stack: Node.js / Express / PostgreSQL

---

## Part 1: Code Review & Debugging

I went through the provided endpoint carefully. The code compiles and runs, but there are several issues — some are classic backend bugs, a couple are security gaps, and one is a data integrity problem that could cause real damage in production.

---

### Issues Found

#### 1. No Input Validation
The code directly accesses fields like `data['name']` and `data['initial_quantity']` without checking if they exist or are the right type. If a client sends a request with a missing field, the server throws an unhandled exception and returns a 500.
**Production impact:** Any malformed payload crashes the endpoint. There's no way to distinguish a bug from intentional abuse, and clients get zero useful feedback.

---


#### 2. Two Separate Commits — No Transaction
The `Product` and `Inventory` records are committed in two separate calls. If the second commit fails for any reason — DB timeout, constraint violation, network hiccup — you're left with a `Product` row that has no `Inventory` record.

**Production impact:** Silent data corruption. You'd end up with ghost products in the system — visible in the product list but with no stock data, causing failures downstream in reporting and order management.

---

#### 3. No Error Handling
There's no try/catch anywhere. Any failure will bubble up as a raw 500 with a stack trace in the response body.

**Production impact:** Security risk (internal details exposed) and terrible developer experience for anyone consuming this API.

---

#### 4. Price Not Type-Checked
Price is passed directly into the model without parsing. If a client sends `"19.99"` as a string instead of a float, behavior depends on the ORM and DB column type — it might store incorrectly or coerce in unexpected ways.

**Production impact:** Pricing bugs in a commerce-adjacent system are serious. Wrong prices in the DB can affect invoicing and supplier relationships.

---

#### 5. No Authentication or Authorization
There's no check that the requesting user actually has permission to create products in the given `warehouse_id`.

**Production impact:** A user from Company A could add products to Company B's warehouse. In a B2B multi-tenant platform, this is a critical security hole. Must check this warehouse belongs to this company OR not.

---

### Corrected Implementation

```js
const { body, validationResult } = require('express-validator');
const { Product, Inventory, Warehouse, sequelize } = require('../models');
const authMiddleware = require('../middleware/auth');

app.post(
  '/api/products',
  authMiddleware,
  [
    // FIX 1: Validate all required fields upfront
    body('name').notEmpty().withMessage('Name is required'),
    body('sku').notEmpty().withMessage('SKU is required'),
    body('price').isFloat({ gt: 0 }).withMessage('Price must be a positive number'),
    body('warehouse_id').isInt().withMessage('Valid warehouse_id required'),
    body('initial_quantity').isInt({ min: 0 }).withMessage('Quantity must be >= 0'),
  ],
  async (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }

    const { name, sku, price, warehouse_id, initial_quantity } = req.body;

    // FIX 6: Authorization — user must belong to the warehouse's company
    const warehouse = await Warehouse.findByPk(warehouse_id);
    if (!warehouse || warehouse.company_id !== req.user.company_id) {
      return res.status(403).json({ error: 'Forbidden' });
    }

    // FIX 2: Check SKU uniqueness before touching the DB
    const existing = await Product.findOne({ where: { sku } });
    if (existing) {
      return res.status(409).json({ error: 'A product with this SKU already exists' });
    }

    // FIX 3: Single atomic transaction for both inserts
    const t = await sequelize.transaction();
    try {
      const product = await Product.create(
        { name, sku, price: parseFloat(price), warehouse_id }, // FIX 5: parse price
        { transaction: t }
      );

      await Inventory.create(
        { product_id: product.id, warehouse_id, quantity: initial_quantity },
        { transaction: t }
      );

      await t.commit();
      return res.status(201).json({
        message: 'Product created successfully',
        product_id: product.id
      });

    } catch (err) {
      // FIX 4: Roll back on failure, return clean error
      await t.rollback();
      console.error('[create_product] Error:', err);
      return res.status(500).json({ error: 'Failed to create product. Please try again.' });
    }
  }
);
```

---

## Part 2: Database Design

The core principle here: inventory is a **relationship** between a product and a warehouse — not a property of either one. The schema is designed to reflect that cleanly while staying easy to extend.

---

### Schema

```sql
-- Companies (top-level tenant)
CREATE TABLE companies (
  id         SERIAL PRIMARY KEY,
  name       VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Warehouses owned by a company
CREATE TABLE warehouses (
  id         SERIAL PRIMARY KEY,
  company_id INTEGER NOT NULL REFERENCES companies(id),
  name       VARCHAR(255) NOT NULL,
  location   TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Suppliers scoped to a company
CREATE TABLE suppliers (
  id            SERIAL PRIMARY KEY,
  company_id    INTEGER NOT NULL REFERENCES companies(id),
  name          VARCHAR(255) NOT NULL,
  contact_email VARCHAR(255),
  contact_phone VARCHAR(50),
  created_at    TIMESTAMP DEFAULT NOW()
);

-- Products: one record per SKU, scoped to a company
CREATE TABLE products (
  id                  SERIAL PRIMARY KEY,
  company_id          INTEGER NOT NULL REFERENCES companies(id),
  supplier_id         INTEGER REFERENCES suppliers(id),
  name                VARCHAR(255) NOT NULL,
  sku                 VARCHAR(100) NOT NULL UNIQUE,
  price               NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
  low_stock_threshold INTEGER NOT NULL DEFAULT 10,
  is_bundle           BOOLEAN DEFAULT FALSE,
  created_at          TIMESTAMP DEFAULT NOW()
);

-- Inventory: quantity per product per warehouse
CREATE TABLE inventory (
  id           SERIAL PRIMARY KEY,
  product_id   INTEGER NOT NULL REFERENCES products(id),
  warehouse_id INTEGER NOT NULL REFERENCES warehouses(id),
  quantity     INTEGER NOT NULL DEFAULT 0 CHECK (quantity >= 0),
  updated_at   TIMESTAMP DEFAULT NOW(),
  UNIQUE (product_id, warehouse_id)
);

-- Audit log: every inventory change is recorded
CREATE TABLE inventory_logs (
  id            SERIAL PRIMARY KEY,
  inventory_id  INTEGER NOT NULL REFERENCES inventory(id),
  change_amount INTEGER NOT NULL,  -- positive = stock in, negative = stock out
  reason        VARCHAR(100),      -- e.g. 'sale', 'return', 'manual_adjustment'
  changed_by    INTEGER REFERENCES users(id),
  created_at    TIMESTAMP DEFAULT NOW()
);

-- Bundle composition (self-referencing)
CREATE TABLE bundle_items (
  id           SERIAL PRIMARY KEY,
  bundle_id    INTEGER NOT NULL REFERENCES products(id),
  component_id INTEGER NOT NULL REFERENCES products(id),
  quantity     INTEGER NOT NULL DEFAULT 1,
  CHECK (bundle_id <> component_id)
);

-- Sales orders and line items (for activity tracking)
CREATE TABLE sales_orders (
  id         SERIAL PRIMARY KEY,
  company_id INTEGER NOT NULL REFERENCES companies(id),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE sales_order_items (
  id           SERIAL PRIMARY KEY,
  order_id     INTEGER NOT NULL REFERENCES sales_orders(id),
  product_id   INTEGER NOT NULL REFERENCES products(id),
  warehouse_id INTEGER NOT NULL REFERENCES warehouses(id),
  quantity     INTEGER NOT NULL CHECK (quantity > 0)
);

-- Indexes
CREATE INDEX idx_inventory_product   ON inventory(product_id);
CREATE INDEX idx_inventory_warehouse ON inventory(warehouse_id);
CREATE INDEX idx_products_company    ON products(company_id);
CREATE INDEX idx_sales_items_product ON sales_order_items(product_id);
CREATE INDEX idx_inventory_logs      ON inventory_logs(inventory_id);
```

---

### Design Decisions

- **Inventory as a join table** — products exist independently of warehouses. A product can live in multiple warehouses; the `inventory` table captures quantity per location with a `UNIQUE(product_id, warehouse_id)` constraint.
- **inventory_logs for audit trail** — inventory quantity should never be mutated silently. Every change gets a log row with a reason and actor. Essential for debugging stock discrepancies.
- **low_stock_threshold on products** — storing it per-product is the simplest approach without over-engineering. If the team confirms per-warehouse thresholds are needed, it moves to the `inventory` table.
- **NUMERIC(10,2) for price** — avoids floating-point precision issues. Money should never be stored as a float.
- **is_bundle + bundle_items** — a self-referencing join table handles bundle composition cleanly. The `CHECK(bundle_id <> component_id)` prevents a product from being a component of itself.
- **company_id on all entities** — enforces multi-tenant isolation at the data layer, not just the application layer.

---

### Questions I'd Ask the Product Team

- What defines "recent" for low-stock alerts — last 7 days? 30 days? Should it be configurable per company?
- Is `low_stock_threshold` global per product, or per product per warehouse?
- Can a product have multiple suppliers? If so, we need a `product_suppliers` join table and logic for preferred supplier on reorder.
- When a bundle is sold, do component inventory levels decrement automatically?
- Should products and warehouses support soft deletion? Hard deletes would break historical order records.
- Are user roles relevant — do warehouse managers have restricted access vs company admins?

---

## Part 3: Low-Stock Alert Endpoint

### Assumptions

| Assumption | Decision |
|---|---|
| "Recent sales activity" | At least 1 unit sold in the last 30 days (configurable via `RECENT_SALES_DAYS` env var) |
| days_until_stockout | `current_stock / avg_daily_sales` over last 30 days. Returns `null` if no velocity data |
| Alert condition | `current_stock < low_stock_threshold` |
| Multi-warehouse | Each warehouse gets its own alert row |
| Sorting | By `days_until_stockout ASC` — most critical first, nulls last |

---

### Implementation

```js
const { pool } = require('../db');
const authMiddleware = require('../middleware/auth');

// Configurable window — defaults to 30 days
const RECENT_SALES_DAYS = parseInt(process.env.RECENT_SALES_DAYS) || 30;

app.get(
  '/api/companies/:company_id/alerts/low-stock',
  authMiddleware,
  async (req, res) => {
    const { company_id } = req.params;

    // Authorization: requesting user must belong to this company
    if (req.user.company_id !== parseInt(company_id)) {
      return res.status(403).json({ error: 'Forbidden' });
    }

    try {
      const query = `
        WITH recent_sales AS (
          -- Aggregate units sold per product/warehouse in the last N days
          -- INNER JOIN here filters out products with no recent activity
          SELECT
            soi.product_id,
            soi.warehouse_id,
            SUM(soi.quantity)::FLOAT / $2 AS avg_daily_sales
          FROM sales_order_items soi
          JOIN sales_orders so ON so.id = soi.order_id
          WHERE so.company_id = $1
            AND so.created_at >= NOW() - INTERVAL '1 day' * $2
          GROUP BY soi.product_id, soi.warehouse_id
        )
        SELECT
          p.id                          AS product_id,
          p.name                        AS product_name,
          p.sku,
          w.id                          AS warehouse_id,
          w.name                        AS warehouse_name,
          inv.quantity                  AS current_stock,
          p.low_stock_threshold         AS threshold,
          CASE
            WHEN rs.avg_daily_sales > 0
            THEN FLOOR(inv.quantity / rs.avg_daily_sales)
            ELSE NULL  -- Avoid division by zero; null = unknown velocity
          END                           AS days_until_stockout,
          s.id                          AS supplier_id,
          s.name                        AS supplier_name,
          s.contact_email               AS supplier_email
        FROM inventory inv
        JOIN products p      ON p.id = inv.product_id
        JOIN warehouses w    ON w.id = inv.warehouse_id
        JOIN recent_sales rs ON rs.product_id = inv.product_id
                             AND rs.warehouse_id = inv.warehouse_id
        LEFT JOIN suppliers s ON s.id = p.supplier_id
        WHERE w.company_id = $1
          AND inv.quantity < p.low_stock_threshold
        ORDER BY days_until_stockout ASC NULLS LAST
      `;

      const { rows } = await pool.query(query, [company_id, RECENT_SALES_DAYS]);

      const alerts = rows.map(row => ({
        product_id:          row.product_id,
        product_name:        row.product_name,
        sku:                 row.sku,
        warehouse_id:        row.warehouse_id,
        warehouse_name:      row.warehouse_name,
        current_stock:       row.current_stock,
        threshold:           row.threshold,
        days_until_stockout: row.days_until_stockout !== null
                               ? parseInt(row.days_until_stockout)
                               : null,
        supplier: row.supplier_id ? {
          id:            row.supplier_id,
          name:          row.supplier_name,
          contact_email: row.supplier_email,
        } : null,
      }));

      return res.status(200).json({
        alerts,
        total_alerts: alerts.length
      });

    } catch (err) {
      console.error('[low_stock_alerts] Error:', err);
      return res.status(500).json({ error: 'Failed to fetch low-stock alerts.' });
    }
  }
);
```

---

### Edge Cases Handled

| Scenario | How It's Handled |
|---|---|
| Product has no supplier | `LEFT JOIN` on suppliers — `supplier` field returns `null` |
| Product has zero recent sales | `INNER JOIN` on `recent_sales` excludes it from results |
| avg_daily_sales is zero | `CASE` statement returns `null` instead of dividing by zero |
| User requests wrong company | `403 Forbidden` returned before any DB query runs |
| DB failure | `try/catch` logs the error, returns 500 without leaking internals |
| Same product, multiple warehouses | Each warehouse gets its own alert row |
| Alert priority | Sorted by `days_until_stockout ASC` — most urgent first |

---

*Prepared for StockFlow Engineering Team*
