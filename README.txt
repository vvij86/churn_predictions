from pyspark.sql import functions as F

schema = "mer_wealth_dev.mer_wealth_mra_mlops"

old = spark.table(
    f"{schema}.member_retention_features"
).filter("as_of_date = '2023-04-30'")

new = spark.table(
    f"{schema}.member_retention_features_validation_apr2023"
).filter("as_of_date = '2023-04-30'")

keys = ["account_id", "as_of_date"]

cols = [
    c for c in old.columns
    if c in new.columns and c not in keys
]

joined = old.alias("o").join(
    new.alias("n"), keys, "inner"
)

result = joined.agg(*[
    F.sum(
        F.when(
            ~F.col(f"o.`{c}`").eqNullSafe(
                F.col(f"n.`{c}`")
            ), 1
        ).otherwise(0)
    ).alias(c)
    for c in cols
])

changes = [
    (c, int(v or 0))
    for c, v in result.first().asDict().items()
]

display(
    spark.createDataFrame(
        changes, ["feature_name", "changed_records"]
    ).filter("changed_records > 0")
     .orderBy(F.desc("changed_records"))
)

print("Matched account records:", joined.count())
