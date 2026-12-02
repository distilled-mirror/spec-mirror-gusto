---
updatedAt: 2026-11-30T18:19:43.000Z
agentTools:
  siteIndex: https://docs.gusto.com/llms.txt
  projectIndex: https://docs.gusto.com/embedded-payroll/llms.txt
---

# What's new in v2026-12-01

To learn more about versions in our API, check out our [Versioning](https://docs.gusto.com/embedded-payroll/docs/api-versioning) and [Version upgrade](https://docs.gusto.com/embedded-payroll/docs/version-upgrade-guide) guides.

## Pay schedules

* Pay schedule responses omit `day_1` and `day_2`. Use `first_pay_period_pay_day`, `second_pay_period_pay_day`, `first_pay_period_end_day`, and `second_pay_period_end_day` instead. This applies to list, show, create, and update responses. Create, update, and preview requests that contain either legacy field now return 422, including when the legacy value is null.
  * Affected endpoints:
    * [Get the pay schedules for a company](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-pay_schedules)
    * [Get a pay schedule](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-pay_schedules-pay_schedule_id)
    * [Create a new pay schedule](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-pay_schedules)
    * [Update a pay schedule](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-pay_schedules-pay_schedule_id)
    * [Preview pay schedule dates](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-pay_schedules-preview)
* Requests to create, update, and preview pay schedules now reject `anchor_pay_date` values that are not achievable given the company's ACH processing time, including dates in the past. Previously these requests were accepted and could produce late payrolls. Updates that keep the existing `anchor_pay_date` unchanged are unaffected.
  * Affected endpoints:
    * [Create a new pay schedule](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-pay_schedules)
    * [Update a pay schedule](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-pay_schedules-pay_schedule_id)
    * [Preview pay schedule dates](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-pay_schedules-preview)

## Compensation and jobs

* `PUT /v1/compensations/:compensation_id` has three changes:
  * `effective_date` changes now return 422 when the new date is on or before an already-run payroll (before the earliest legal effective date). Previously the effective-date window was enforced only on create. Updates that keep the existing `effective_date` unchanged are unaffected.
  * Any update to a compensation that has already been processed on a payroll now returns 422, including requests that only change `title` or resend the stored values unchanged. Previously these edits were accepted and rewrote the compensation that past payrolls were paid at. To change pay going forward, create a new compensation with `POST /v1/jobs/:job_id/compensations`. To change the title, use `PUT /v1/jobs/:job_id`.
  * Calculated-but-unprocessed payrolls paid at the updated compensation have `calculated_at` reset, so those drafts must be recalculated before they can be submitted. Previously an in-place edit left those drafts calculated at the old rate. This is enabled per company as Gusto rolls it out; until it is enabled for a company, the endpoint behaves as it did before, on this version as well. Once enabled, a draft created or calculated concurrently with the update may still carry the old rate, and the endpoint can return 409 when any of the company's unprocessed payrolls whose pay period ends on or after the effective date is locked by another operation.
  * Affected endpoint:
    * [Update a compensation](https://docs.gusto.com/embedded-payroll/reference/put-v1-compensations-compensation_id)
* A job's `rate` is now `null` when the job has no current compensation, instead of `"0.00"`. It remains a formatted two-decimal string whenever a compensation exists. This aligns it with `payment_unit`, which was already `null` in the same situation. A job can have no compensation when it is inactive, historical, or still mid-onboarding. This applies wherever a job is returned.
  * Affected endpoints:
    * [Get a job](https://docs.gusto.com/embedded-payroll/reference/get-v1-jobs-job_id)
    * [Update a job](https://docs.gusto.com/embedded-payroll/reference/put-v1-jobs-job_id)
    * [Get jobs for an employee](https://docs.gusto.com/embedded-payroll/reference/get-v1-employees-employee_id-jobs)
    * [Create a job](https://docs.gusto.com/embedded-payroll/reference/post-v1-employees-employee_id-jobs)
    * [Get an employee](https://docs.gusto.com/embedded-payroll/reference/get-v1-employees)
    * [Get employees of a company](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-employees)

## Payrolls and reimbursements

* `DELETE /v1/companies/:company_id/payrolls/:payroll_id` now returns 422 when synchronous deletion is attempted on a payroll with more than 25 payroll items. Sending `async=true` enqueues the deletion through the existing async worker. The threshold applies to all payroll items, including those marked excluded.
  * Affected endpoints:
    * [Delete a payroll](https://docs.gusto.com/embedded-payroll/reference/delete-v1-companies-company_id-payrolls)
* `PUT /v1/companies/:company_id/payrolls/:payroll_id/prepare` now accepts at most 25 `employee_uuids` (previously 100), matching the cap on new off-roster employees added in a single call. Requests with more than 25 return 422.
  * Affected endpoints:
    * [Prepare a payroll for update](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-payrolls-payroll_id-prepare)
* `POST /v1/companies/:company_id/payrolls` now returns 422 when creating an off-cycle payroll with more than 25 `employee_uuids`, matching the existing 25-employee roster-add cap on payroll prepare.
  * Affected endpoints:
    * [Create an off-cycle payroll](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-payrolls)
* Reimbursements are excluded from `fixed_compensation_types` for both regular and off-cycle payrolls.
* Reimbursements are also excluded from the company-level `fixed_compensations` array in the company response.
  * Affected endpoint:
    * [Get a company](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies)
* Off-cycle payrolls no longer include `Reimbursement` as an entry in the per-employee `fixed_compensations` array. Reimbursements are returned in the dedicated `reimbursements` array on each employee compensation block. Regular payrolls already had this change in `v2025-11-15`.
  * Affected endpoints:
    * [Get all payrolls for a company](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-payrolls)
    * [Get a single payroll](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-payrolls-payroll_id)
    * [Prepare a payroll for update](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-payrolls-payroll_id-prepare)
    * [Update a payroll by ID](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-payrolls)
    * [Create an off-cycle payroll](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-payrolls)
* `PUT /v1/companies/:company_id/payrolls/:payroll_id` no longer accepts reimbursements as `fixed_compensations` entries with `name: "Reimbursement"` on off-cycle payrolls. Reimbursements are sent in the dedicated `reimbursements` array on each employee compensation block. Regular payrolls already had this change in `v2025-11-15`.
  * Affected endpoints:
    * [Update a payroll by ID](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-payrolls)
* Removed `compensation_multiplier` from items in the `hourly_compensations` array.
  * Affected endpoints:
    * [Get all payrolls for a company](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-payrolls)
    * [Get a single payroll](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-payrolls-payroll_id)
    * [Update a payroll by ID](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-payrolls)
    * [Prepare a payroll for update](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-payrolls-payroll_id-prepare)
    * [Calculate a payroll](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-payrolls-payroll_id-calculate)
* `totals` is removed from the valid `include` values for `GET /v1/companies/:company_id/payrolls/:payroll_id`. The option was ignored: `totals` are always included for calculated and processed payrolls.
  * Affected endpoints:
    * [Get a single payroll](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-payrolls-payroll_id)

## Funding and bank accounts

* `GET /v1/companies/:company_id/bank_accounts` now returns every enabled bank account for the company, not just the default. The `default` field identifies the default account, and response order is not guaranteed. Earlier versions always return a single bank account.
  * Affected endpoints:
    * [Get all company bank accounts](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-bank-accounts)
* `POST /v1/companies/:company_id/bank_accounts` accepts a new optional `is_default` boolean parameter (defaults to `true`). When `true` or omitted, the new account becomes the default and the company's previous default is no longer disabled, so a company may have more than one enabled funding method (earlier versions disable the previous default). When `false`, the company's current default funding method is unchanged, unless the company has no existing default, in which case the new account becomes the default.
  * Affected endpoint:
    * [Create a company bank account](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-bank-accounts)
* `POST /v1/companies/:company_id/bank_accounts` now handles credentials that match a bank account the company already has. If `is_default` is `true` and the existing account is not the default, the existing account becomes the default and is returned with 200. If `is_default` is `false` and the existing account is the default, the request returns 422. To change the default, use [Set a company bank account as the default](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-bank-accounts-set-default).
  * Affected endpoint:
    * [Create a company bank account](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-bank-accounts)
* Bank account responses (list, create, and verify) include two new fields: `funding_method_uuid` (the UUID of the funding method backing the bank account) and `default` (whether this is the company's default bank account).
  * Affected endpoints:
    * [Get all company bank accounts](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-bank-accounts)
    * [Create a company bank account](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-bank-accounts)
    * [Verify a company bank account](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-bank-accounts-verify)
* `reverse_wire_enabled` on company bank account responses is now set per bank account. It is `true` only on the account whose reverse wire funding method is enabled, and `false` on the company's other accounts. Earlier versions return the same company-wide value on every account.
  * Affected endpoints:
    * [Get all company bank accounts](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-bank-accounts)
    * [Create a company bank account](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-bank-accounts)
    * [Verify a company bank account](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-bank-accounts-verify)
* New `PUT /v1/companies/:company_id/bank_accounts/:bank_account_uuid/set_default` makes an enabled company bank account the company's default funding method. The account must be enabled but does not need to be verified. A disabled account returns 422. Calling it on the current default returns 200 and changes nothing. Requests on earlier API versions are rejected.
  * Affected endpoint:
    * [Set a company bank account as the default](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-bank-accounts-set-default)
* `PUT /v1/companies/:company_id/payrolls/:payroll_id` accepts an optional `selected_funding_method_uuid` to pay the payroll from a specific company ACH bank account, using the `funding_method_uuid` from the bank accounts list. `null` clears the selection and omitting the field leaves it unchanged. An unknown, non-ACH, or other-company UUID returns 422. Earlier versions ignore the field. Payroll show, prepare, and update responses return the funding method the payroll will be paid from as `selected_funding_method_uuid` (the selected account, or the default when none is selected).
  * Affected endpoints:
    * [Update a payroll by ID](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-payrolls)
    * [Get a single payroll](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-payrolls-payroll_id)
    * [Prepare a payroll for update](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-payrolls-payroll_id-prepare)
* Payroll prepare and update responses include `eligible_funding_methods`, the ACH funding methods the payroll can be paid from. Each item has `uuid`, `type`, `bank_account_uuid`, `is_default`, and `is_selected`. This is enabled per partner as Gusto rolls it out; until then the field is omitted.
  * Affected endpoints:
    * [Prepare a payroll for update](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-payrolls-payroll_id-prepare)
    * [Update a payroll by ID](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-payrolls)
* `GET /v1/companies/:company_uuid/wire_in_requests` now returns wire-in requests newest-first (most recently created first). Earlier versions return them oldest-first. The list is paginated.
  * Affected endpoints:
    * [Get all Wire In Requests for a company](https://docs.gusto.com/embedded-payroll/reference/get-companies-company_uuid-wire_in_request_uuid)

## Sensitive data: SSN and EIN

* Requests that send a masked SSN or EIN (for example `XXX-XX-6789` or `XX-XXX6789`) now return 422 with `error_key` `ssn` or `ein`, category `invalid_attribute_value`, and the message "Ssn cannot be a masked value" or "Ein cannot be a masked value". Earlier versions handle a masked value differently on each endpoint.
  * Contractor `ssn` and `ein`: [Create a contractor](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_uuid-contractors), [Update a contractor](https://docs.gusto.com/embedded-payroll/reference/put-v1-contractors-contractor_uuid). Earlier versions ignore a masked `ssn` and return 200. For a masked `ein`, earlier versions return "EIN must be 9 digits".
  * Company `ein`
    * [Update a company's federal tax details](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-federal_tax_details)—earlier versions return "EIN must be 9 digits". If the value is `XX-XXX` followed by the last four digits of the EIN on file, earlier versions keep that EIN and return 200.
    * [Create a partner managed company](https://docs.gusto.com/embedded-payroll/reference/post-v1-partner-managed-companies)—earlier versions return "EIN must be 9 digits".
    * [Create a company](https://docs.gusto.com/embedded-payroll/reference/post-v1-provision)—earlier versions return "EIN must be 9 digits".
  * Employee `ssn`: [Create an employee](https://docs.gusto.com/embedded-payroll/reference/post-v1-employees), [Update an employee.](https://docs.gusto.com/embedded-payroll/reference/put-v1-employees). Earlier versions return "SSNs must be 9 digits".
  * Historical employee `ssn`: [Create a historical employee](https://docs.gusto.com/embedded-payroll/reference/post-v1-historical_employees), [Update a historical employee](https://docs.gusto.com/embedded-payroll/reference/put-v1-historical_employees). Earlier versions return "SSNs must be 9 digits".
  * People batch `person.ssn`: [Create a people batch](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-people_batches). The request still returns 201. The item fails with the masked value error in [Get a people batch](https://docs.gusto.com/embedded-payroll/reference/get-v1-people_batches-people_batch_uuid). Earlier versions fail the item with "SSNs must be 9 digits".
  * Signatory `ssn`: [Create a signatory](https://docs.gusto.com/embedded-payroll/reference/post-v1-company-signatories), [Invite a signatory](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_uuid-signatories-invite), [Update a signatory](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_uuid-signatories-signatory_uuid). On create, earlier versions return "SSNs must be 9 digits". On update, earlier versions ignore a masked `ssn`, keep the SSN on file, and return 200.
* Duplicate-EIN collision responses now return a resolution-specific `message`, keyed by the `resolution` metadata (`migrate`, `unsuspend_and_migrate`, or `manual_support`), instead of the generic "EIN is already in use" message.
  * Affected endpoints:
    * [Create a partner managed company](https://docs.gusto.com/embedded-payroll/reference/post-v1-partner-managed-companies)
    * [Update a company's federal tax details](https://docs.gusto.com/embedded-payroll/reference/put-v1-companies-company_id-federal_tax_details)
* Contractor responses no longer include `ein`. Earlier versions return the masked EIN in `ein`, the same field that create and update accept. The new `masked_ein` field returns the masked EIN, and `has_ein` indicates whether an EIN is on file.
  * Affected endpoints:
    * [Get a contractor](https://docs.gusto.com/embedded-payroll/reference/get-v1-contractors-contractor_uuid)
    * [Get contractors of a company](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_uuid-contractors)
    * [Create a contractor](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_uuid-contractors)
    * [Update a contractor](https://docs.gusto.com/embedded-payroll/reference/put-v1-contractors-contractor_uuid)
* W-9 document SSN and EIN fields no longer return the masked value in `value`. For these fields, `value` is `null`, the masked value is in a new `masked_value` attribute, and a new `has_value` boolean indicates whether the field holds a value. A field that does not apply to the recipient keeps `"N/A"` in `value`.
  * Affected endpoints:
    * [Get all contractor documents](https://docs.gusto.com/embedded-payroll/reference/get-v1-contractor-documents)
    * [Get a contractor document](https://docs.gusto.com/embedded-payroll/reference/get-v1-contractor-document)
    * [Sign a contractor document](https://docs.gusto.com/embedded-payroll/reference/put-v1-contractor-document-sign)

## Request validation

* `PUT /v1/company_benefits/:company_benefit_id/employee_benefits` (bulk) now returns 422 for params that do not apply to the company benefit, instead of silently dropping them and returning 200. This covers `retirement_loan_identifier` on a benefit that is not "Other - taxable" and `coverage_amount` on a benefit that is not group term life. The single-record employee benefit endpoints already rejected both.
  * Affected endpoints:
    * [Bulk update employee benefits for a company benefit](https://docs.gusto.com/embedded-payroll/reference/put-v1-company_benefits-company_benefit_id-employee_benefits)
* `GET /v1/companies/:company_id/payment_configs` and `PUT /v1/companies/:company_id/payment_configs` now return 422 with category `invalid_operation` when the company is not partner-managed by the requesting application, instead of 404 with category `not_found`.
  * Affected endpoints:
    * [Get a company's payment configs](https://docs.gusto.com/embedded-payroll/reference/get-v1-company-payment-configs)
    * [Update a company's payment configs](https://docs.gusto.com/embedded-payroll/reference/put-v1-company-payment-configs)
* `GET /v1/companies/:company_id/tax_payments` now returns 422 when `jurisdiction` contains a code that is not `US` or a US state code, for example `ZZ`. Earlier versions accept any two-letter code, and an unknown code matches no payments.
  * Affected endpoints:
    * [Get all tax payments for a company](https://docs.gusto.com/embedded-payroll/reference/get-tax-payments)

## Money formatting

* A direct deposit split amount is now expressed in dollars rather than cents. When `split_by` is `Amount`, `split_amount` is a two-decimal currency string in responses (`"5.00"` for $5.00, where the field previously returned `500`). Requests accept a string of dollars with at most two decimal places, such as `"5"`, `"5.5"`, `".5"`, or `"5.00"`; surrounding whitespace is ignored. Other values return 422 instead of being truncated or converted, including JSON numbers, strings with more than two decimal places (`"5.000"`, `"5.005"`), signs (`"+5.00"`, `"-5.00"`), commas (`"5,000.00"`), exponents (`"1e3"`), underscores, and a hex prefix. `split_by: 'Percentage'` is unaffected, and a `null` split amount still means "the remainder".
  * Affected endpoints:
    * [Get payment method for an employee](https://docs.gusto.com/embedded-payroll/reference/get-v1-employees-employee_id-payment_method)
    * [Update payment method for an employee](https://docs.gusto.com/embedded-payroll/reference/put-v1-employees-employee_id-payment_method)
* `split_amount` uses the same dollar format (`"5.00"` for $5.00, where the field previously returned `500`) for the responses in the following endpoints when `split_by` is `Amount`. These endpoints accept no `split_amount` input, so there is no new request validation. `split_by: 'Percentage'` and `null` remainders are unaffected.
  * Affected endpoints:
    * [Get employee payment details for a company](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-employees-payment_details)
    * [Get a contractor's payment method](https://docs.gusto.com/embedded-payroll/reference/get-v1-contractors-contractor_uuid-payment_method)
    * [Update a contractor's payment method](https://docs.gusto.com/embedded-payroll/reference/put-v1-contractors-contractor_id-payment_method)
* `payroll_taxes[].amount` changes from a JSON number (`30.0`) to a two-decimal string (`"30.00"`). `company_taxes[].amount` was already a string and changes value only where the amount was not already two decimals (`"5.0"` becomes `"5.00"`). The two tax arrays no longer differ in JSON type.
  * Affected endpoints:
    * [Get a single payroll](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-payrolls-payroll_id)
* The employees annual FICA wage report now returns `fica_wage` as a two-decimal string, such as `"83325.99"`, instead of a JSON number, such as `83325.99`. If your integration reads this field as a number, update it to handle a string. The report's format is set by the API version you used when you requested it, not the version you use to download it, so a report requested before you upgrade still contains numbers. To get strings, request a new report on the new version.
  * Affected endpoints:
    * [Create an employees annual FICA wage report](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-reports-employees_annual_fica_wage)
* Pay stub `gross_pay` and `net_pay` are now formatted to two decimal places (e.g. `"880.00"` instead of `"880.0"`). Both remain JSON strings.
  * Affected endpoints:
    * [Get an employee's pay stubs](https://docs.gusto.com/embedded-payroll/reference/get-v1-employees-employee_uuid-pay_stubs)
* Contractor payment `wage`, `wage_total`, `bonus`, and `reimbursement` are now formatted to two decimal places (e.g. `"500.00"` instead of `"500.0"`). All four remain JSON strings. `hours` is unaffected. `hourly_rate` is padded to at least two decimals but never rounded, because it is stored with six decimal places, so the number of decimals on that field varies (`12.345678` is returned in full). This applies wherever a contractor payment is returned, including payments embedded in contractor payment group responses. The contractor payment index response also formats its aggregate totals to two decimal places: `wages` and `reimbursements` on the top-level `total` object, and `wage_total` and `reimbursement_total` on each group.
  * Affected endpoints:
    * [Get contractor payments for a company](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-contractor_payments)
    * [Get a single contractor payment](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-contractor_payment-contractor-payment)
    * [Create a contractor payment](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-contractor_payments)
    * [Get contractor payments](https://docs.gusto.com/embedded-payroll/reference/get-v1-contractors-contractor_uuid-payments)
    * [Get a contractor payment group](https://docs.gusto.com/embedded-payroll/reference/get-v1-contractor_payment_groups-contractor_payment_group_id)
    * [Create a contractor payment group](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-contractor_payment_groups)
    * [Preview a contractor payment group](https://docs.gusto.com/embedded-payroll/reference/post-v1-companies-company_id-contractor_payment_groups-preview)
* `ytd_employee_deduction_amount` and `ytd_company_contribution_amount` are now formatted to two decimal places (e.g. `"50.10"` instead of `"50.1"`). Both remain JSON strings. This matches the published OpenAPI examples for this schema, which already showed two decimal places.
  * Affected endpoints:
    * [Get year-to-date benefit amounts from a different company](https://docs.gusto.com/embedded-payroll/reference/get-employee-ytd-benefit-amounts-from-different-company)
* Minimum wage `wage` is now formatted to two decimal places (e.g. `"10.50"` instead of `"10.5"`). It remains a JSON string. This applies to the location minimum wage endpoint and to every place an employee minimum wage is returned, including the `minimum_wages` array embedded in compensation and employee responses.
  * Affected endpoints:
    * [Get minimum wages for a location](https://docs.gusto.com/embedded-payroll/reference/get-v1-locations-location_uuid-minimum_wages)
    * [Get a compensation](https://docs.gusto.com/embedded-payroll/reference/get-v1-compensations-compensation_id)
    * [Get an employee](https://docs.gusto.com/embedded-payroll/reference/get-v1-employees)
    * [Get employees of a company](https://docs.gusto.com/embedded-payroll/reference/get-v1-companies-company_id-employees)
* Benefit summary amounts are now formatted to two decimal places (e.g. `"60.00"` instead of `"60.0"`). They remain JSON strings. This applies at every level of the summary response: the top-level totals, each entry in `employees`, and each entry in `payroll_benefits`. Affected fields are `company_benefit_deduction`, `company_benefit_contribution`, `benefit_deduction`, `benefit_contribution`, `gross_pay`, and `imputed_pay`. Applies to `GET /v1/company_benefits/:company_benefit_id/summary`.
  * Affected endpoints:
    * [Get company benefit summary by company benefit id.](https://docs.gusto.com/embedded-payroll/reference/get-v1-benefits-company_benefit_id-summary)
* Earnings statement amounts are now display-formatted currency strings (e.g. `"$2,100.00"` instead of `"2100.0"`), matching the gross earnings and summary sections, which already were. This covers `check_amount` plus `current_amount` and `ytd_amount` on `employee_taxes`, `company_taxes`, `employee_deductions`, and `employer_contributions`. The format differs from the two-decimal strings used elsewhere in this version because the earnings statement is a display payload: amounts carry a currency symbol and thousands separators. `Total Hours Worked` in the summary is unaffected.
  * Affected endpoint:
    * [Get an employee earnings statement](https://docs.gusto.com/embedded-payroll/reference/get-v1-payrolls-payroll_uuid-employees-employee_uuid-earnings_statement)
* `fast_payment_limit` in the company payment configs response is now formatted to two decimal places (e.g. `"5000.00"` instead of `"5000.0"`). It remains a JSON string, and a company with no configured limit still returns `null`. The read and update endpoints render the same payload, so both are affected.
  * Affected endpoints:
    * [Get a company's payment configs](https://docs.gusto.com/embedded-payroll/reference/get-v1-company-payment-configs)
    * [Update a company's payment configs](https://docs.gusto.com/embedded-payroll/reference/put-v1-company-payment-configs)
