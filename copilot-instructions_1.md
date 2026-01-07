Copilot Instructions (SQL Server + ETL SPs + SSIS)
System Context (KP MIF Outbound - ECM)
•	Detect active and recently changed ECM authorizations; group by provider; generate 1 file per provider; send via secure email; log closed-loop audit.
•	ECM CPT codes: G9008, G9012.
•	Active: EffectiveFrom <= today AND EffectiveTo >= today.
•	Updated: LastUpdatedOn > last successful run.
•	Group by Provider NPI + TAXID; exclude "Default Provider" and "Independent Living Systems" providers.
•	For each member, use the most recent KP ECM MIF (ImportDataXL DJ MemberID; MAX FileImportID with FileImportStatus >= 3; ClientID='KPECM' and FileType='FlatFile').
•	Outbound layout: columns A..BV and substitutions:
•	ECM Provider Org Name -> Provider Business Name
•	ECM Provider NPI -> Provider LTCProviderNPI
•	ECM Auth Start/End -> Authorization EffectiveFrom/EffectiveTo
•	Authorization Number -> AuthorizationID
•	Email per provider:
•	Filename: {ProviderNPI}ILS_ECM_MIF{YYYYMMDD}.csv
•	Subject: SECURE ILS ECM Authorization List – {Provider Name}
Audit / Closed-loop (mandatory)
•	For each authorization sent:
•	(A) Link: update/insert MemberServiceReferralLinkedServices with DateSentToProvider=GETDATE(), ProviderServiceStatus=2 (Pending), Deleted=0.
•	(B) Insert: MemberServiceReferralTransactionHistory (TransactionType=MIF, Direction=Outbound, etc.).
•	(C) Insert: MemberServiceReferralTransactionHistoryData: 1 row per ColumnName/ColumnValue EXACTLY as sent (NO transforms).
•	If open ECM referral is missing, or email is missing, or KP ECM MIF record is missing: exclude and log exception.
ETL Stored Procedure Standard
•	SET NOCOUNT ON; SET XACT_ABORT ON;
•	TRY/CATCH with THROW; transaction only where applicable. - Idempotency: if re-executed, do not duplicate the audit; use natural keys and/or TransactionHistoryId.
•	Do not use SELECT *.
•	Validate/normalize output data (NULLs, trimming), but DO NOT alter what is audited in TransactionHistoryData.
Performance Standard
•	Avoid RBAR (Row-By-Row Processing); prefer set-based operations.
•	Indexes: suggest them if repetitive JOINs/WHERE clauses are used on large tables.
•	Use temporary tables with keys and indexes when necessary.

