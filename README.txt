%sql
ALTER TABLE mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features
RENAME TO mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_bkp_20261204;




%sql
ALTER TABLE mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_fum_corrected
RENAME TO mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features;



%sql
SHOW TABLES IN mer_wealth_dev.mer_wealth_mra_mlops;

