'''
my_dbt_project/
│
├── dbt_project.yml
├── profiles.yml   (usually outside repo)
├── packages.yml
├── README.md
│
├── models/
│   ├── staging/
│   │   ├── oracle/
│   │   │   ├── stg_orders.sql
│   │   │   ├── stg_customers.sql
│   │   │   └── schema.yml
│   │   │
│   │   └── salesforce/
│   │       ├── stg_accounts.sql
│   │       └── schema.yml
│   │
│   ├── intermediate/
│   │   ├── int_orders_enriched.sql
│   │   └── schema.yml
│   │
│   ├── marts/
│   │   ├── core/
│   │   │   ├── dim_customers.sql
│   │   │   ├── dim_products.sql
│   │   │   ├── fct_orders.sql
│   │   │   └── schema.yml
│   │   │
│   │   └── finance/
│   │       ├── fct_revenue.sql
│   │       └── schema.yml
│   │
│   └── schema.yml
│
├── seeds/
│   ├── country_codes.csv
│   └── exchange_rates.csv
│
├── snapshots/
│   ├── customers_snapshot.sql
│
├── macros/
│   ├── generate_surrogate_key.sql
│   ├── scd2_macro.sql
│   └── utils.sql
│
├── tests/
│   ├── assert_positive_amount.sql
│
├── analyses/
│   └── ad_hoc_analysis.sql
│
└── docs/
    └── overview.md
