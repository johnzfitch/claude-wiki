---
title: "Vanta"
source_url: https://claude.com/marketplace/plugins/vanta
description: "The Vanta plugin connects Claude to Vanta's security and compliance platform through the Vanta MCP server. List failing compliance tests, get test-specific remediation context, and fix failing tests with code changes — directly from your Claude session."
updated: 2026-12-28
---

# Vanta

The Vanta plugin connects Claude to Vanta's security and compliance platform through the Vanta MCP server. List failing compliance tests, get test-specific remediation context, and fix failing tests with code changes — directly from your Claude session.

[Add to Claude](https://claude.ai/plugins/id/ddb08eb4-f76e-4bae-ac1b-a2d350d9ad3e%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install vanta@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** IT and security, Code, Logs and errors, Pull requests
- **Source:** [GitHub](https://github.com/vantainc/vanta-mcp-plugin)
- **Listed:** April 2026
- **More info:** [Developer website](https://github.com/VantaInc/vanta-mcp-plugin)

The Vanta plugin brings your trust program directly into Claude. You can ask questions about your compliance status, understand which tests need attention, and draft infrastructure fixes without leaving where you work. Vanta remains your source of truth, while Claude becomes a powerful orchestrator for your security and compliance workflows. The plugin includes two specialized skills to start. List Tests prioritizes failures by framework, cloud provider, or status so you know what to tackle first. Fix Test writes targeted IaC remediation against your local code and opens a pull request when you're ready.

**How to use:** After installation, ask questions in plain language. Try "What's my SOC 2 completion status?", "Show all my most important failing tests", "Draft a PR to fix my infrastructure misconfigurations within this repo", or "Summarize our gaps ahead of the audit". Go to the [Vanta Help Center](https://help.vanta.com/en/articles/14094979-connecting-to-vanta-mcp#h_887ce3f337) to learn more.

## What’s included

### Connectors

- **Vanta Aus**: Connects to mcp.aus.vanta.com
- **Vanta EU**: Connects to mcp.eu.vanta.com
- **Vanta Us**: Connects to mcp.vanta.com
  - Plugin URL: `https://mcp.vanta.com/mcp`
  - Sign-in: Required
  - Tools: `addAnswerLibraryTags`, `addDocumentsToEvidenceRequest`, `addKnowledgeBaseResource`, `addKnowledgeBaseTags`, `addPendingAnswerLibraryQuestionAnswers`, `addTagsToCategory`, `approvePendingAnswerLibraryQuestionAnswers`, `assignTestOwnership`, `checkRemainingPolicyDrafts`, `createControllerProcessingActivity`, `createControls`, `createCustomDocuments`, `createDataController`, `createDataInventoryCustomFields`, `createDataSubjectRequest`, `createPolicies`, `createPolicyControlMappings`, `createPrivacyAssessment`, `createPrivacyAssessmentVersion`, `createProcessorCategoryOfProcessing`, `createRiskScenarios`, `createTPRMVendorCustomFields`, `createTagCategories`, `createThirdPartyTicket`, `createTprmCustomResourceTypes`, `createVendors`, `createVendorsFromDiscovered`, `deactivateControls`, `deactivateTestEntities`, `deactivateTests`, `deleteControllerProcessingActivity`, `deleteDataController`, `deleteDataInventoryCustomField`, `deletePolicy`, `deletePrivacyAssessmentSeries`, `deleteProcessorCategoryOfProcessing`, `deleteTagCategories`, `downloadPolicy`, `editAnswerLibraryQuestionAnswers`, `editPendingAnswerLibraryQuestionAnswers`, `evaluateEvidence`, `fetchTrustCenterContent`, `generatePolicy`, `getAccessReviewDetails`, `getAgentRemediationPrompt`, `getAnswerLibraryEntriesCount`, `getAnswerLibraryQuestionAnswers`, `getAnswerLibraryTags`, `getAssessmentFindings`, `getAutomatedTestDetails`, `getControlDetailsAndStatus`, `getControlToPolicyMappingSuggestions`, `getControllerProcessingActivityDetails`, `getCreateThirdPartyTicketOptions`, `getDataSubjectRequestDetails`, `getEnabledRelationshipOptions`, `getEvidenceRequestDetailsTool`, `getFrameworkRequirements`, `getFrameworkSections`, `getKnowledgeBaseInsights`, `getKnowledgeBaseTags`, `getPendingAnswerLibraryQuestionAnswers`, `getPersonGroups`, `getPoliciesAcceptanceStats`, `getPolicyContents`, `getPolicyContradictions`, `getPolicyTemplateHtml`, `getPrivacyAssessmentDetails`, `getProcessorCategoryOfProcessingDetails`, `getQuestionnaireDetails`, `getRiskScenario`, `getRiskSettings`, `getSlaInconsistencies`, `getSlas`, `getTprmAssessmentTypeRules`, `getUploadedEvidenceContents`, `getVendorAssessmentMetadata`, `linkControllerProcessingActivityAndAssessmentSeries`, `linkObjectsToRiskScenario`, `linkRiskScenarioToImpactAssessment`, `linkThirdPartyTicketToObject`, `listAccessAccounts`, `listAccessAccountsForUser`, `listAccessRequests`, `listAccessReviews`, `listAccessSystems`, `listAssessmentQuestionsWithResponses`, `listAssessments`, `listAuditRequests`, `listAudits`, `listCommitmentTypes`, `listCommitments`, `listComputers`, `listConnectedIntegrations`, `listContracts`, `listControllerProcessingActivities`, `listControls`, `listDataControllers`, `listDataInventoryCustomFields`, `listDataProcessingVendors`, `listDataSubjectRequests`, `listDiscoveredVendors`, `listEvidenceRequests`, `listFrameworks`, `listIssues`, `listKnowledgeBaseResources`, `listOffboardingTasks`, `listPersonnel`, `listPersonnelGroups`, `listPolicies`, `listPolicyTemplates`, `listPolicyVersions`, `listPrivacyAssessmentTemplates`, `listPrivacyAssessments`, `listProcessorCategoriesOfProcessing`, `listQuestionnaires`, `listRemovedPolicies`, `listRiskRegisters`, `listRiskScenarios`, `listStandardCommitments`, `listStandardPapers`, `listTagCategories`, `listTests`, `listThirdPartyTicketingIntegrations`, `listTprmAssessmentAutomations`, `listTprmAssessmentTypes`, `listTprmCustomFields`, `listTprmCustomResourceTypes`, `listTprmVendorQuestionnaires`, `listTprmVendorSpreadsheetQuestionnaires`, `listVantaTaskObjectTypes`, `listVantaTasks`, `listVendors`, `listVulnerabilities`, `listVulnerableAssets`, `modifyTagCategories`, `modifyTags`, `reactivateControls`, `reactivateTestEntities`, `reactivateTests`, `rejectPendingAnswerLibraryQuestionAnswers`, `removeAnswerLibraryTags`, `removeDataSubjectRequestEvidence`, `removeKnowledgeBaseTags`, `removeTagsFromCategory`, `rerunQuestionnaire`, `searchKnowledgeBase`, `searchPolicyContents`, `searchVendorDocumentation`, `setTprmAssessmentAutomations`, `setTprmAssessmentTypeRules`, `submitImpactAssessmentForApproval`, `submitPolicyForApprovalDirectly`, `triggerTestRun`, `unlinkControllerProcessingActivityAndAssessmentSeries`, `unlinkRiskScenarioFromImpactAssessment`, `updateControl`, `updateControllerProcessingActivity`, `updateDataController`, `updateDataInventoryCustomField`, `updateDataSubjectRequest`, `updateIssue`, `updateKnowledgeBaseResource`, `updatePolicyDetails`, `updatePrivacyAssessment`, `updateProcessorCategoryOfProcessing`, `updateRiskCategory`, `updateRiskScenario`, `updateSla`, `updateVendors`, `uploadDataSubjectRequestEvidenceFromS3`, `uploadDocumentFromS3`, `uploadNewPolicyDraft`, `uploadPrivacyAssessmentFromS3`, `uploadPrivacyAssessmentVersionFromS3`, `upload_local_file`

### Skills

- **fix-test**: Fix a failing Vanta compliance test by generating code changes and opening a pull request
- **list-tests**: Show failing Vanta compliance tests, prioritized by what can be fixed from this repository
- **test-remediation**: Fix failing Vanta compliance tests using code. Apply when the user mentions Vanta tests, compliance test failures, remediation, test IDs (e.g., "cloudtrail-log-file-validation"), Vanta URLs (app.vanta…
