import importlib

import ml_mscs_mrt_investment_features as inv
import ml_mscs_mrt_consolidated_features as con

importlib.reload(inv)
importlib.reload(con)

from ml_mscs_mrt_consolidated_features import (
    run_consolidated_feature_pipeline
)

print("Modules reloaded successfully")
