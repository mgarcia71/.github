/* =====================================================================
   GitHub Copilot Instructions – SSMS 22 / SQL Server
   =====================================================================

   Target:
   - SQL Server 2019+
   - T-SQL only

   Coding Rules:
   - NO SELECT *
   - ALWAYS schema-qualify objects
   - Explicit column lists only
   - Uppercase SQL keywords

   Safety & Security:
   - Parameters only (no literals in WHERE)
   - NO dynamic SQL unless explicitly requested
   - No NOLOCK
   - Do not expose PII (SSN, DOB, etc.)

   Performance:
   - Write SARGABLE predicates
   - No functions on indexed columns
   - Avoid implicit conversions
   - OLTP workload assumed

   Stored Procedures:
   - SET NOCOUNT ON
   - TRY/CATCH with THROW
   - Short, explicit transactions
   - No business logic beyond data access

   Maintainability:
   - Readability over clever SQL
   - Comment non-obvious logic
   - Consistent aliasing

   ===================================================================== */
