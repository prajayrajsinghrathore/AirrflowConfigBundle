# RLAM Airflow Config Bundle

**Version:** Managed by `tags.txt`  
**Type:** DAG Bundle - Configuration Only

## Purpose

This repository contains versioned configuration for the RLAM config-driven Airflow pipeline. Changes to configs are automatically validated and versioned via Azure DevOps pipeline, then fetched by Airflow using GitDagBundle.

## Structure

```
AirflowConfigBundle/
├── README.md
├── tags.txt                           # Version tracking (semantic versioning)
├── azure-pipelines.yml                # CI/CD pipeline for validation
├── config/
│   ├── data_sources/                  # Data source YAML configs
│   │   ├── finnhub.yaml
│   │   ├── finnhub_stage.yaml
│   │   ├── framework_joke_api.yaml
│   │   ├── joke_api_test.yaml
│   │   ├── mock_market_data_test.yaml
│   │   └── simple_test.yaml
│   ├── global_settings.yaml           # Global pipeline settings
│   └── validation_config.yaml         # Data quality validation rules
```

## Versioning

Uses semantic versioning via `tags.txt`:
- **BREAKING:** Incompatible changes (e.g., removing required fields)
- **feat:** New data sources or features
- **Default:** Bug fixes and minor updates

Pipeline automatically:
1. Validates configs against schemas
2. Increments version
3. Creates Git tag (e.g., `prod-v1.2.3`)
4. Airflow pulls latest via GitDagBundle

## Usage

### Add New Data Source

1. Create YAML in `config/data_sources/`
2. Follow schema from main repo `config/schemas/data_source_schema.yaml`
3. Commit and push
4. Pipeline validates and tags automatically
5. Airflow picks up on next refresh (default: 5 minutes)

### Update Existing Config

1. Edit YAML file
2. Add `[BREAKING]` or `[feat]` to commit message if needed
3. Push - pipeline handles versioning

## Connection to Main Repo

The main pipeline repo (`ConfigDrivenDataPipeline`) contains:
- ✅ Airflow infrastructure code
- ✅ `rlam-airflow-framework` package (DAG factory, transformers, etc.)
- ✅ Schema definitions (`config/schemas/`)
- ✅ Docker image
- ✅ Helm charts

This config bundle is fetched at runtime using GitDagBundle configured in Helm values.

## Deployment

Airflow fetches configs automatically - no manual deployment needed.

**Helm Configuration (in main repo):**
```yaml
dag_bundle_config_list:
  - name: "config-bundle"
    git_conn_id: "azure_devops_git"
    tracking_ref: "refs/tags/prod-v*"
    kwargs:
      refresh_interval: 300  # 5 minutes
```

## Rollback

To rollback to a previous version:
```bash
git checkout prod-v1.0.0
git tag -f prod-v1.0.1
git push origin prod-v1.0.1 --force
```

Airflow will detect the tag change and pull the old config.
