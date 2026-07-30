Bronze Bucket Name - yt-data-pipeline-bronze-ap-south-1-danish
Silver Bucket Name - yt-data-pipeline-silver-ap-south-1-danish
Gold Bucket Name -  yt-data-pipeline-gold-ap-south-1-danish

Script Bucket - yt-data-pipeline-script-ap-south-1-danish

SNS ARN - see SNS_ARN in .env
AWS Account ID - see AWS_ACCOUNT_ID in .env

Glue Bronze - yt_pipeline_bronze_dev
Glue Silver - yt_pipeline_silver_dev
Glue Gold -  yt_pipeline_gold_dev


--bronze_database yt_pipeline_bronze_dev
--bronze_table raw_statistics
--silver_bucket yt-data-pipeline-silver-ap-south-1-danish
--silver_database yt_pipeline_silver_dev
--silver_table clean_statistics

--silver_database yt_pipeline_silver_dev
--gold_bucket yt-data-pipeline-gold-ap-south-1-danish
--gold_database yt_pipeline_gold_dev