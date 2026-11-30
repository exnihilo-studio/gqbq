# GA to BigQuery Export

This data product is dedicated to exporting Google Analytics data to BigQuery for analysis and reporting.

This data product exports Google Analytics (GA4) data to BigQuery. Genesis created the
project, this repository and the export's service account. The export is not finished yet:
follow the steps below.

## Next steps

### 1. Give the service account access in Google Analytics

Genesis cannot do this for you. For each property below, open Google Analytics, go to
*Admin → Property access management* and add the service account of the property's environment
with the **Editor** role. This is done in Google Analytics, not in GCP IAM.

### dev

- Service account: `gqbq-dev-ga-export@gn-gqbq-dev-ens.iam.gserviceaccount.com`
- Properties:
  - `poetai`: property `383880885`, raw dataset `gn-dev-dwh-ens.analytics_383880885`
- Views created in the `dev` dataset: `poetai_events`

### prod

- Service account: `gqbq-prod-ga-export@gn-gqbq-prod-ens.iam.gserviceaccount.com`
- No property targets `prod` yet, so this service account does not exist yet. It is
  created by `create_data_product` once a property with `environment: prod` is added
  to `ga_properties`.

### 2. Create the BigQuery link

Run the `create_data_product` pipeline for this data product again. The first run could not
create the link because the service account had no access yet (a `403` naming the property is
expected). Once access is granted, the run creates the link and Google starts to export.

### 3. Wait about 24 hours

Google writes the first `events_*` tables up to about 24 hours after the link is created, and
the views cannot be created before then. Check that the `events_*` tables exist in the raw
datasets listed above.

### 4. Create the views

In this repository:

1. Set `create_views: true` in `data_product_definition.yml` and commit it.
2. Run the *provision_resources* workflow: a push to a branch provisions `dev`, a tag provisions
   `prod`.

This creates the readable views, over the raw datasets, in the data product's BigQuery dataset.
Your team group and this data product's deployment service account can read the raw datasets.

## Later changes

- **Add a property:** add it to `ga_properties` in the `create_data_product` config (after
  giving the service account access on it, as in step 1) and run the pipeline. Wait about 24
  hours, then run the *provision_resources* workflow to create its views.
- **Remove a property:** run the *provision_resources* workflow first, then remove the property
  from the `create_data_product` config and run the pipeline.
- **Change `export_daily` or `export_streaming`:** change them in the `create_data_product`
  config and in `data_product_definition.yml`: the latter decides which views are created.

`ga_properties.yml` is rewritten by every `create_data_product` run: do not edit it
here. `data_product_definition.yml` is yours to edit.
