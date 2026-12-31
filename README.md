# vendor-demand-forecasting

### Project Structure Setup
mkdir -p .github/workflows \
data/{raw,processed} \
notebooks \
src/ml_project/{data,features,models,evaluation,serving,pipelines,utils} \
tests/{unit,integration} \
scripts deployment resources docs && \
touch \
.github/workflows/{ci.yml,deploy.yml} \
src/ml_project/__init__.py \
src/ml_project/data/{__init__.py,ingestion.py,validation.py} \
src/ml_project/features/{__init__.py,engineering.py} \
src/ml_project/models/{__init__.py,train.py,predict.py,tune.py} \
src/ml_project/evaluation/{__init__.py,metrics.py} \
src/ml_project/serving/{__init__.py,inference.py} \
src/ml_project/pipelines/__init__.py \
src/ml_project/utils/{__init__.py,config.py,logger.py} \
tests/unit/__init__.py \
tests/integration/__init__.py \
docs/architecture.md \
data/raw/.gitkeep \
data/processed/.gitkeep \
notebooks/.gitkeep \
scripts/.gitkeep \
deployment/.gitkeep \
resources/.gitkeep \
.env.example \
.gitignore \
Makefile \
pyproject.toml \
requirements.txt \
README.md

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


Workflow	Purpose	                                            When it runs
ci.yml	    Validate Python code, run linting and tests	        Push / Pull Request
deploy.yml	Deploy ML jobs, code and resources to Databricks	Merge to main or manual trigger