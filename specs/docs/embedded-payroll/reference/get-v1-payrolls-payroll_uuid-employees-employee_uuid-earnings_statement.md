---
updatedAt: 2026-11-17T01:14:45.000Z
agentTools:
  siteIndex: https://docs.gusto.com/llms.txt
  projectIndex: https://docs.gusto.com/embedded-payroll/llms.txt
---

# Get an employee earnings statement

Get an employee's earnings statement for the specified payroll as JSON. The statement has the same content as the pay stub PDF: gross earnings, taxes, deductions, employer contributions, a pay summary, and time off balances.

Amounts in this response are display strings that include a currency symbol and thousands separators, for example `"$2,100.00"`.

To download the pay stub as a PDF, use [GET /v1/payrolls/{payroll_id}/employees/{employee_id}/pay_stub](ref:get-v1-payrolls-payroll_uuid-employees-employee_uuid-pay_stub).

scope: `pay_stubs:read`

# OpenAPI definition

```json
{
  "openapi": "3.1.0",
  "tags": [
    {
      "name": "Payrolls"
    }
  ],
  "info": {
    "title": "Gusto API",
    "version": "2026-12-01",
    "termsOfService": "https://gusto.com/about/terms/developer-terms-of-service",
    "description": "Welcome to Gusto's Embedded Payroll API documentation!",
    "contact": {
      "name": "Developer Relations",
      "email": "developer@gusto.com"
    },
    "x-release-status": "stable"
  },
  "servers": [
    {
      "url": "https://api.gusto-demo.com",
      "description": "Demo",
      "x-speakeasy-server-id": "demo"
    }
  ],
  "security": [
    {
      "CompanyAccessAuth": []
    }
  ],
  "components": {
    "schemas": {
      "Not-Found-Error-Object": {
        "description": "Not Found \n  \nThe requested resource does not exist. Make sure the provided ID/UUID is valid.",
        "type": "object",
        "required": [
          "errors"
        ],
        "properties": {
          "errors": {
            "type": "array",
            "items": {
              "type": "object",
              "required": [
                "error_key",
                "category"
              ],
              "properties": {
                "error_key": {
                  "type": "string",
                  "description": "Specifies where the error occurs. Typically this key identifies the attribute/parameter related to the error."
                },
                "category": {
                  "type": "string",
                  "description": "Specifies the type of error. The category provides error groupings and can be used to build custom error handling in your integration."
                },
                "message": {
                  "type": "string",
                  "description": "Provides details about the error - generally this message can be surfaced to an end user."
                }
              }
            }
          }
        },
        "x-examples": {
          "not_found": {
            "errors": [
              {
                "error_key": "request",
                "category": "not_found",
                "message": "The requested resource was not found."
              }
            ]
          },
          "deprecated_accept_terms_of_service": {
            "errors": [
              {
                "error_key": "request",
                "category": "deprecated_endpoint",
                "message": "The requested endpoint is no longer supported in the requested API version. Use POST /v1/partner_managed_companies/:company_uuid/terms_of_service instead"
              }
            ]
          },
          "deprecated_retrieve_terms_of_service": {
            "errors": [
              {
                "error_key": "request",
                "category": "deprecated_endpoint",
                "message": "The requested endpoint is no longer supported in the requested API version. Use PUT /v1/partner_managed_companies/:company_uuid/terms_of_service instead"
              }
            ]
          }
        }
      },
      "Earnings-Statement-Address": {
        "description": "An address printed on an earnings statement.",
        "type": "object",
        "properties": {
          "street_1": {
            "type": "string",
            "description": "The first line of the street address.",
            "readOnly": true
          },
          "street_2": {
            "type": [
              "string",
              "null"
            ],
            "description": "The second line of the street address.",
            "readOnly": true
          },
          "city": {
            "type": "string",
            "description": "The city.",
            "readOnly": true
          },
          "state": {
            "type": "string",
            "description": "The two-letter state code.",
            "readOnly": true
          },
          "zip": {
            "type": "string",
            "description": "The ZIP code.",
            "readOnly": true
          },
          "country": {
            "type": "string",
            "description": "The country.",
            "readOnly": true
          }
        }
      },
      "Earnings-Statement-Correction": {
        "description": "A correction applied to a benefit deduction or employer contribution. Empty when there is no correction.",
        "type": "object",
        "properties": {
          "type": {
            "type": "string",
            "description": "The kind of correction.",
            "readOnly": true
          },
          "base_amount": {
            "type": "number",
            "description": "The amount before the correction.",
            "readOnly": true
          },
          "correction_amount": {
            "type": "number",
            "description": "The correction amount.",
            "readOnly": true
          }
        }
      },
      "Earnings-Statement": {
        "description": "The representation of an employee earnings statement for one payroll. Amount fields are display strings with a currency symbol and thousands separators, for example `$2,100.00`.",
        "type": "object",
        "x-examples": {
          "success_status": {
            "is_draft": false,
            "formatted_pay_period": "Oct 7, 2021 - Oct 22, 2021",
            "formatted_check_date": "Oct 26, 2021",
            "show_oregon_specific_info": false,
            "record_line_items": [],
            "employee_gross_earnings": [
              {
                "name": "Regular Hours",
                "label": "Salaried",
                "tooltip": "The total regular hours and wages you've earned.",
                "rate": "$34.62",
                "hours": "86.666667",
                "amount": "$3,000.00",
                "ytd_amount": "$3,000.00"
              }
            ],
            "employee_gross_earnings_total": {
              "name": "Totals",
              "hours": "86.666667",
              "amount": "$3,000.00",
              "ytd_amount": "$3,000.00"
            },
            "is_off_cycle": false,
            "off_cycle_display_name": "",
            "is_historical": false,
            "is_reconciliation_payroll": false,
            "is_converted_to_check": true,
            "check_amount": "$2,100.00",
            "company": {
              "name": "Roc",
              "trade_name": "",
              "address": {
                "street_1": "39057 Broderick Light",
                "street_2": "Apt. 612",
                "city": "Lake Cara",
                "state": "CA",
                "zip": "94107",
                "country": "US"
              }
            },
            "employee": {
              "name": "Calvin Hobbes",
              "masked_ssn": "XXX-XX-6789",
              "personal_note": "",
              "address": {
                "street_1": "3121 Milky Way",
                "street_2": "",
                "city": "San Francisco",
                "state": "CA",
                "zip": "94107",
                "country": "US"
              }
            },
            "employee_taxes": [
              {
                "name": "Federal Income Tax",
                "asterisk": "",
                "current_amount": "$816.05",
                "ytd_amount": "$816.05",
                "tooltip": "Federal income tax is calculated on a graduated rate."
              }
            ],
            "company_taxes": [
              {
                "name": "Social Security",
                "current_amount": "$186.00",
                "ytd_amount": "$186.00",
                "tooltip": "Social Security tax paid by your employer."
              }
            ],
            "employee_deductions": [
              {
                "name": "Health Insurance",
                "type": "Medical",
                "current_amount": "$100.00",
                "ytd_amount": "$100.00",
                "has_correction": false,
                "correction": {}
              }
            ],
            "employer_contributions": [
              {
                "name": "401(k)",
                "type": "401(k)",
                "current_amount": "$50.00",
                "ytd_amount": "$50.00",
                "has_correction": false,
                "correction": {}
              }
            ],
            "summary": [
              {
                "name": "Gross Earnings",
                "current_amount": "$3,000.00",
                "ytd_amount": "$3,000.00",
                "tooltip": "This is the total amount of regular, bonus, and other wages you've earned, including taxable benefits.",
                "reimbursement_list": ""
              },
              {
                "name": "Net Pay",
                "current_amount": "$2,100.00",
                "ytd_amount": "$2,100.00",
                "tooltip": "Gross earnings less taxes, deductions, and imputed pay.",
                "reimbursement_list": ""
              },
              {
                "name": "Check Amount",
                "current_amount": "$2,100.00",
                "ytd_amount": "$2,100.00",
                "tooltip": "Net pay plus any reimbursements.",
                "reimbursement_list": ""
              }
            ],
            "time_off_policies": [
              {
                "name": "Sick",
                "details": [
                  {
                    "description": "Hours used this period",
                    "hours": "0.00"
                  },
                  {
                    "description": "Hours accrued this period",
                    "hours": "+6.00"
                  },
                  {
                    "description": "Remaining Sick Balance",
                    "hours": "0.00"
                  }
                ]
              }
            ],
            "footer": {
              "imputed_pay_info": false,
              "show_help_center_link": false,
              "has_custom_withholding": false,
              "has_benefit_correction": false
            }
          }
        },
        "properties": {
          "is_draft": {
            "type": "boolean",
            "description": "Whether the payroll is still a draft.",
            "readOnly": true
          },
          "formatted_pay_period": {
            "type": "string",
            "description": "The pay period as display text, for example `Oct 7, 2021 - Oct 22, 2021`.",
            "readOnly": true
          },
          "formatted_check_date": {
            "type": "string",
            "description": "The check date as display text, for example `Oct 26, 2021`.",
            "readOnly": true
          },
          "show_oregon_specific_info": {
            "type": "boolean",
            "description": "Whether the statement shows Oregon specific information. This is `true` when Oregon statewide transit or similar Oregon employee income tax applies to the employee.",
            "readOnly": true
          },
          "record_line_items": {
            "type": "array",
            "description": "One line of text for each payment record on the statement, in the form `Description: $amount`. The array is empty when there are no payment records.",
            "items": {
              "type": "string"
            },
            "readOnly": true
          },
          "employee_gross_earnings": {
            "type": "array",
            "description": "The earning lines for the payroll, such as regular hours, overtime, and bonuses. Per-location header and subtotal rows are not included.",
            "readOnly": true,
            "items": {
              "type": "object",
              "properties": {
                "name": {
                  "type": "string",
                  "description": "The name of the earning, for example `Regular Hours`."
                },
                "label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "A label that describes the earning, for example `Salaried`."
                },
                "tooltip": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Help text that explains the earning."
                },
                "rate": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The pay rate as a display string, for example `$34.62`."
                },
                "hours": {
                  "type": [
                    "string",
                    "number",
                    "null"
                  ],
                  "description": "The hours for the earning."
                },
                "amount": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The amount for this payroll as a display string."
                },
                "ytd_amount": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The year-to-date amount as a display string."
                }
              }
            }
          },
          "employee_gross_earnings_total": {
            "type": "object",
            "description": "The totals row for gross earnings, including imputed pay.",
            "readOnly": true,
            "properties": {
              "name": {
                "type": "string",
                "description": "The row name, `Totals`."
              },
              "hours": {
                "type": [
                  "string",
                  "number"
                ],
                "description": "The total hours for the payroll."
              },
              "amount": {
                "type": "string",
                "description": "The total gross amount for this payroll as a display string."
              },
              "ytd_amount": {
                "type": "string",
                "description": "The total year-to-date gross amount as a display string."
              }
            }
          },
          "is_off_cycle": {
            "type": "boolean",
            "description": "Whether the payroll is an off-cycle payroll.",
            "readOnly": true
          },
          "off_cycle_display_name": {
            "type": [
              "string",
              "null"
            ],
            "description": "The display name of the off-cycle reason. This is `null` when the payroll is not an off-cycle payroll.",
            "readOnly": true
          },
          "is_historical": {
            "type": "boolean",
            "description": "Whether the payroll is a historical payroll that was entered into Gusto after it was paid elsewhere.",
            "readOnly": true
          },
          "is_reconciliation_payroll": {
            "type": "boolean",
            "description": "Whether the payroll is a reconciliation payroll.",
            "readOnly": true
          },
          "is_converted_to_check": {
            "type": "boolean",
            "description": "Whether the payment was converted to a check.",
            "readOnly": true
          },
          "check_amount": {
            "type": "string",
            "description": "The check amount as a display string, for example `$2,100.00`.",
            "readOnly": true
          },
          "company": {
            "type": "object",
            "description": "The company that ran the payroll.",
            "readOnly": true,
            "properties": {
              "name": {
                "type": "string",
                "description": "The legal name of the company."
              },
              "trade_name": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "The trade name of the company."
              },
              "address": {
                "description": "The company filing address.",
                "$ref": "#/components/schemas/Earnings-Statement-Address"
              }
            }
          },
          "employee": {
            "type": "object",
            "description": "The employee that the statement is for.",
            "readOnly": true,
            "properties": {
              "name": {
                "type": "string",
                "description": "The full name of the employee."
              },
              "masked_ssn": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "The Social Security number with all but the last four digits masked, for example `XXX-XX-6789`."
              },
              "personal_note": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "A note to the employee that is printed on the statement."
              },
              "address": {
                "description": "The employee home address on the check date. This field is not present when the employee has no home address.",
                "$ref": "#/components/schemas/Earnings-Statement-Address"
              }
            }
          },
          "employee_taxes": {
            "type": "array",
            "description": "The taxes withheld from the employee.",
            "readOnly": true,
            "items": {
              "type": "object",
              "properties": {
                "name": {
                  "type": "string",
                  "description": "The name of the tax."
                },
                "asterisk": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "A footnote marker for the tax. This is an empty string when there is no footnote."
                },
                "current_amount": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The amount withheld in this payroll as a display string. This is `null` when there is no amount for this payroll."
                },
                "ytd_amount": {
                  "type": "string",
                  "description": "The amount withheld year to date as a display string."
                },
                "tooltip": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Help text that explains the tax."
                }
              }
            }
          },
          "company_taxes": {
            "type": "array",
            "description": "The taxes paid by the employer for the employee.",
            "readOnly": true,
            "items": {
              "type": "object",
              "properties": {
                "name": {
                  "type": "string",
                  "description": "The name of the tax."
                },
                "current_amount": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The amount paid in this payroll as a display string. This is `null` when there is no amount for this payroll."
                },
                "ytd_amount": {
                  "type": "string",
                  "description": "The amount paid year to date as a display string."
                },
                "tooltip": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Help text that explains the tax."
                }
              }
            }
          },
          "employee_deductions": {
            "type": "array",
            "description": "The deductions withheld from the employee pay, such as benefits and garnishments.",
            "readOnly": true,
            "items": {
              "type": "object",
              "properties": {
                "name": {
                  "type": "string",
                  "description": "The name of the deduction."
                },
                "type": {
                  "type": "string",
                  "description": "The type of the deduction."
                },
                "current_amount": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The amount deducted in this payroll as a display string. This is `null` when there is no amount for this payroll."
                },
                "ytd_amount": {
                  "type": "string",
                  "description": "The amount deducted year to date as a display string."
                },
                "has_correction": {
                  "type": [
                    "boolean",
                    "null"
                  ],
                  "description": "Whether the deduction includes a correction."
                },
                "correction": {
                  "description": "The correction details. This is empty when `has_correction` is not `true`.",
                  "$ref": "#/components/schemas/Earnings-Statement-Correction"
                }
              }
            }
          },
          "employer_contributions": {
            "type": "array",
            "description": "The contributions that the employer makes for the employee, such as benefits.",
            "readOnly": true,
            "items": {
              "type": "object",
              "properties": {
                "name": {
                  "type": "string",
                  "description": "The name of the contribution."
                },
                "type": {
                  "type": "string",
                  "description": "The type of the contribution."
                },
                "current_amount": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The amount contributed in this payroll as a display string. This is `null` when there is no amount for this payroll."
                },
                "ytd_amount": {
                  "type": "string",
                  "description": "The amount contributed year to date as a display string."
                },
                "has_correction": {
                  "type": [
                    "boolean",
                    "null"
                  ],
                  "description": "Whether the contribution includes a correction."
                },
                "correction": {
                  "description": "The correction details. This is empty when `has_correction` is not `true`.",
                  "$ref": "#/components/schemas/Earnings-Statement-Correction"
                }
              }
            }
          },
          "summary": {
            "type": "array",
            "description": "The pay summary rows, such as gross earnings, taxes, net pay, and check amount.",
            "readOnly": true,
            "items": {
              "type": "object",
              "properties": {
                "name": {
                  "type": "string",
                  "description": "The name of the summary row."
                },
                "current_amount": {
                  "type": [
                    "string",
                    "number"
                  ],
                  "description": "The value for this payroll. This is a display string for currency rows, and the hours worked for the `Total Hours Worked` row."
                },
                "ytd_amount": {
                  "type": [
                    "string",
                    "number"
                  ],
                  "description": "The year-to-date value. This is a display string for currency rows, and a number of hours for the `Total Hours Worked` row."
                },
                "tooltip": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Help text that explains the row."
                },
                "reimbursement_list": {
                  "type": [
                    "array",
                    "null"
                  ],
                  "description": "The reimbursements in the row. This is an array for the `Total Reimbursements` row, and `null` for all other rows.",
                  "items": {
                    "type": "object"
                  }
                }
              }
            }
          },
          "time_off_policies": {
            "type": "array",
            "description": "The time off balances for the employee.",
            "readOnly": true,
            "items": {
              "type": "object",
              "properties": {
                "name": {
                  "type": "string",
                  "description": "The name of the time off policy."
                },
                "details": {
                  "type": "array",
                  "description": "The balance lines for the policy.",
                  "items": {
                    "type": "object",
                    "properties": {
                      "description": {
                        "type": "string",
                        "description": "What the line shows, for example `Hours used this period`."
                      },
                      "hours": {
                        "type": "string",
                        "description": "The hours as text. Hours accrued carry a leading `+`."
                      }
                    }
                  }
                }
              }
            }
          },
          "footer": {
            "type": "object",
            "description": "Flags that control the footer notes on the statement.",
            "readOnly": true,
            "properties": {
              "imputed_pay_info": {
                "type": "boolean",
                "description": "Whether income tax was adjusted for imputed pay."
              },
              "show_help_center_link": {
                "type": "boolean",
                "description": "Whether the statement shows a link to the overtime help center article."
              },
              "has_custom_withholding": {
                "type": "boolean",
                "description": "Whether the employee has a custom withholding."
              },
              "has_benefit_correction": {
                "type": "boolean",
                "description": "Whether a benefit correction applies to this statement."
              }
            }
          }
        },
        "x-tags": [
          "Payrolls"
        ],
        "required": [
          "is_draft",
          "formatted_pay_period",
          "formatted_check_date",
          "check_amount",
          "company",
          "employee",
          "employee_gross_earnings",
          "employee_taxes",
          "company_taxes",
          "employee_deductions",
          "employer_contributions",
          "summary",
          "time_off_policies",
          "footer"
        ]
      }
    },
    "securitySchemes": {
      "CompanyAccessAuth": {
        "type": "http",
        "scheme": "bearer",
        "description": "Company-level authentication"
      }
    }
  },
  "paths": {
    "/v1/payrolls/{payroll_id}/employees/{employee_id}/earnings_statement": {
      "get": {
        "summary": "Get an employee earnings statement",
        "parameters": [
          {
            "name": "X-Gusto-API-Version",
            "in": "header",
            "schema": {
              "type": "string",
              "enum": [
                "2026-12-01"
              ],
              "default": "2026-12-01"
            },
            "description": "Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used."
          },
          {
            "name": "payroll_id",
            "in": "path",
            "description": "The UUID of the payroll",
            "required": true,
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "employee_id",
            "in": "path",
            "description": "The UUID of the employee",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "x-gusto-rswag": true,
        "operationId": "get-v1-payrolls-payroll_uuid-employees-employee_uuid-earnings_statement",
        "security": [
          {
            "CompanyAccessAuth": []
          }
        ],
        "description": "Get an employee's earnings statement for the specified payroll as JSON. The statement has the same content as the pay stub PDF: gross earnings, taxes, deductions, employer contributions, a pay summary, and time off balances.\n\nAmounts in this response are display strings that include a currency symbol and thousands separators, for example `\"$2,100.00\"`.\n\nTo download the pay stub as a PDF, use [GET /v1/payrolls/{payroll_id}/employees/{employee_id}/pay_stub](ref:get-v1-payrolls-payroll_uuid-employees-employee_uuid-pay_stub).\n\nscope: `pay_stubs:read`",
        "tags": [
          "Payrolls"
        ],
        "x-gusto-integration-type": [
          "embedded"
        ],
        "responses": {
          "200": {
            "description": "successful",
            "content": {
              "application/json": {
                "examples": {
                  "success_status": {
                    "value": {
                      "$ref": "#/components/schemas/Earnings-Statement/x-examples/success_status"
                    }
                  }
                },
                "schema": {
                  "$ref": "#/components/schemas/Earnings-Statement"
                }
              }
            }
          },
          "404": {
            "description": "Not Found\n\nThe requested resource does not exist. Make sure the provided UUID is valid.\n",
            "content": {
              "application/json": {
                "examples": {
                  "not_found": {
                    "value": {
                      "$ref": "#/components/schemas/Not-Found-Error-Object/x-examples/not_found"
                    }
                  }
                },
                "schema": {
                  "$ref": "#/components/schemas/Not-Found-Error-Object"
                }
              }
            }
          }
        }
      }
    }
  }
}
```
