# vendor-demand-forecasting

### Project Structure Setup
mkdir -p .github/workflows configs notebooks src tests scripts resources docs artifacts && \
touch .github/workflows/{ci.yml,deploy.yml} \
configs/{dev.yml,staging.yml,prod.yml} \
src/{__init__.py,config.py,data.py,preprocessing.py,features.py,model.py,train.py,evaluate.py,predict.py,metrics.py,utils.py} \
tests/{__init__.py,test_data.py,test_features.py,test_model.py,test_metrics.py} \
scripts/{bootstrap.py,train.py,evaluate.py,predict.py} \
{pyproject.toml,requirements.txt,README.md,.gitignore,.env.example,Makefile}

### Understand the project structure
Component	        Responsibility
data/	            Raw and processed datasets
notebooks/	        Exploration and experimentation
scripts/	        Executable pipeline entry points
src/data/	        Data loading and validation
src/features/	    Feature engineering
src/models/	        Training, tuning and evaluation
src/optimization/	Inventory optimization decisions
src/serving/	    Loading models and generating predictions
src/utils/	        Shared configuration and logging
tests/	            Automated testing
resources/	        Databricks jobs and deployment resources
.github/workflows/	CI/CD automation

