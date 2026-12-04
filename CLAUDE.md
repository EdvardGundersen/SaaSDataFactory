# CLAUDE.md

Azure Data Factory `see-adf-saas` (Norway East) as ADF Studio Git JSON. Edit in ADF Studio or by hand; ADF Studio commits to `main` and publishes ARM templates to `adf_publish` (`publish_config.json`). No build, tests or CI here.

- `linkedService/saas_OperationsDW.json` → **prod** `seeprod1.database.windows.net` / `saas_OperationsDW` (system-assigned managed identity, managed private endpoint `seeprod1`). Every pipeline acts on prod.
- `pipeline/Svc_SOSSDB_*` are service pipelines wrapping one stored procedure each: `SeeSharedSys.spSee_DataUpdated_Control_Process`, `september.spSept_SQLImport_GetExternalData_Ctl`, `september.spSept_ProcessAzureTabular_CTL`. Their `storedProcedureParameters` must match the procedure signatures.
- Scheduled: `SOSS_Operation_Legacy_Process` (trigger `Every15Minutes_07_21`, every 15 min with no hour limit) processes `operations$*` update-control keys; `SOSSProcess_EOD` (00:01 UTC) runs SQLImport AutoRun 1 and 9, cleans logs and fully processes every tenant cube `Seebrite<TenantID>` (tenants from `[authorization].[Organization]`). `Azure Tabular Processor check` is stopped.
- The database side (procedures, `DataUpdated_Control`, `SQLImports_JobGroup`, `SQLImports`) lives in `..\SaaS_Operation_Database` and `SeptemberDW_MasterAzure`. Its `CLAUDE.md` ("Refresh chain and orchestration") describes the whole chain; the lineage page there shows these pipelines.
- The NorgesGruppen customer databases (`kiwi_`, `meny_`, `spar_` and `kjopmannshuset_OperationsDW` on `seeprod2`) are not run from here. Their factories are in `..\NG_DataFactory\see-adf-*`. There, a linked service also named `saas_OperationsDW` points to the customer database (see the workspace `..\CLAUDE.md`).
- Folder names and descriptions mix Norwegian and English.
