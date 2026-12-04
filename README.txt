import inspect
import ml_mscs_mrt_investment_features as inv

print(inv.__file__)

source = inspect.getsource(inv)

print("has_monthly_valuation_asof:",
      "has_monthly_valuation_asof" in source)

print("has_valuation_inputs:",
      "has_valuation_inputs" in source)
