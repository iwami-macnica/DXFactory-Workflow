## ドメインモデル全体図

```mermaid
classDiagram
direction LR

%% ========== WF_Dir ==========
namespace WF_Dir {
  class DirPerson {
    PersonCode: String
    DisplayName: String
    Email: String
    Grade: String
    ExternalIds: String
    CachedAt: Date and time
    IsArchived: Boolean
  }
  class DirOrg {
    OrgCode: String
    Name: String
    OrgLevel: String
    OrgType: String
    Path: String
    StartAt: Date and time
    EndAt: Date and time
    IsArchived: Boolean
  }
  class DirRole {
    RoleCode: String
    Name: String
    IsArchived: Boolean
  }
  class DirMemberShip {
    MemberShipCode: String
    StartAt: Date and time
    EndAt: Date and time
    IsPrimary: Boolean
    Note: String
    IsArchived: Boolean
  }
  class DirOrgRoleApprove {
    OrgRoleApproveCode: String
    Level: Integer
    PriorityUse: Integer
    IsArchived: Boolean
  }
  class DirDelegation {
    FromPersonId: String
    ToPersonId: String
    ValidFrom: Date and time
    ValidTo: Date and time
    IsArchived: Boolean
  }
}

%% ========== WF_Admin ==========
namespace WF_Admin {
  class WFDefinition {
    WorkflowCode: String
    Name: String
    RequestNoPrefix: String
    IsActive: Boolean
    Version: Integer
    IsArchived: Boolean
  }
  class CodeSequence {
    Prefix: String
    Year: Integer
    CurrentNo: Integer
    IsArchived: Boolean
  }
  class RequestViewer {
    TargetType: String
    TargetId: String
    ValidFrom: Date and time
    ValidTo: Date and time
    IsArchived: Boolean
  }
}

%% ========== WF_Core ==========
namespace WF_Core {
  class Request {
    RequestNo: String
    WorkflowCode: String
    Title: String
    State: RequestState
    AnchorOrgId: String
    SubmittedAt: Date and time
    RouteTotalCost: Decimal
    ExternalRef: String
    CallbackUrl: String
    IsArchived: Boolean
    CurrentRound: Integer
  }
  class Approval {
    ApprovalSeq: Integer
    Action: ApprovalAction
    ActionAt: Date and time
    Comment: String
    IsDelegated: Boolean
    IsArchived: Boolean
    TargetRound: Integer
  }
  class WfTask {
    Status: TaskStatus
    CreatedAt: Date and time
    DueOn: Date and time
    Priority: Integer
    IsArchived: Boolean
  }
  class RequestStep {
    StepSeq: Integer
    StepKind: StepKind
    ApprovalMode: ApprovalMode
    QuorumK: Integer
    Status: String
    StartedAt: Date and time
    CompletedAt: Date and time
    RouteStepRef: String
    IsArchived: Boolean
    TargetRound: Integer
  }
  class RequestAttachment {
    Category: String
    Note: String
    IsArchived: Boolean
  }
}

%% ========== WF_Route ==========
namespace WF_Route {
  class RouteDefinition {
    WorkFlowCode: String
    Name: String
    Category: String
    WorkflowPrefix: String
    RestUrl: String
    Version: Integer
    EffectiveFrom: Date and time
    EffectiveTo: Date and time
    IsActive: Boolean
    IsArchived: Boolean
  }
  class RouteRule {
    ApprovalRouteCode: String
    Name: String
    DecisionOrder: Integer
    ConditionType: ConditionType
    CustomCondition: String
    IsActive: Boolean
    IsArchived: Boolean
  }
  class RuleCondition {
    Seq: Integer
    AttrCode: String
    Operator: ConditionOperator
    ValueText: String
    ValueDecimal: Decimal
    ValueDate: Date and time
    ValueBoolean: Boolean
    ValueEnumCode: String
    IsArchived: Boolean
  }
  class RouteStep {
    Seq: Integer
    StepKind: StepKind
    TargetType: TargetType
    TargetPersonId: String
    TargetOrgId: String
    TargetRoleCode: String
    Level: Integer
    ApprovalMode: ApprovalMode
    QuorumK: Integer
    AutoApproval: Boolean
    DisplayName: String
    IsArchived: Boolean
  }
  class RouteResolution {
    ResolvedAt: Date and time
    IsArchived: Boolean
  }
  class RequestManagerSlot {
    Level: Integer
    PersonId: String
    OrgId: String
    DisplayName: String
    IsArchived: Boolean
  }
}

%% ========== WF_Forms ==========
namespace WF_Forms {
  class FormTemplate {
    TemplateCode: String
    Name: String
    Version: Integer
    IsActive: Boolean
    IsArchived: Boolean
  }
  class FormSection {
    FormSectionCode: Integer
    DisplayOrder: Integer
    Title: String
    IsDisplayLine: Boolean
    IsArchived: Boolean
  }
  class FormField {
    FormFieldCode: String
    DataType: AttrDataType
    Label: String
    DisplayOrder: Integer
    IsArchived: Boolean
  }
  class FieldValue {
    FormFieldCode: String
    ValueText: String
    ValueDecimal: Decimal
    ValueDate: Date and time
    ValueBoolean: Boolean
    ValueEnumCode: String
    IsArchived: Boolean
  }
  class FieldValueLine {
    FormSectionCode: String
    FormFieldCode: String
    Seq: Integer
    ValueText: String
    ValueDecimal: Decimal
    ValueDate: Date and time
    ValueBoolean: Boolean
    ValueEnumCode: String
    IsArchived: Boolean
  }
  class FormRouteConditionAttrField {
    AttrCode: String
    DataType: AttrDataType
    Label: String
    DisplayOrder: Integer
    IsArchived: Boolean
  }
  class FormRouteStepAttrField {
    AttrCode: String
    Label: String
    DisplayOrder: Integer
    IsArchived: Boolean
  }
}

%% ========== WF_Notify ==========
namespace WF_Notify {
  class NotificationTemplate {
    Code: String
    Channel: NotificationChannel
    Locale: String
    SubjectTpl: String
    BodyTpl: String
    IsActive: Boolean
    IsArchived: Boolean
  }
  class NotificationLog {
    Event: NotificationEvent
    Recipients: String
    Subject: String
    Body: String
    SentAt: Date and time
    Status: String
    LastError: String
    IsArchived: Boolean
  }
}

%% ========== WF_Integration ==========
namespace WF_Integration {
  class QueueJob {
    JobType: JobType
    Status: JobStatus
    PayloadJson: String
    Attempts: Integer
    MaxAttempts: Integer
    NextRunAt: Date and time
    LastError: String
    CorrelationId: String
    IsArchived: Boolean
  }
  class QueueJobLog {
    Status: JobStatus
    Message: String
    LoggedAt: Date and time
    IsArchived: Boolean
  }
}

%% ========== WF_Config ==========
namespace WF_Config {
  class FeatureFlag {
    Code: String
    Enabled: Boolean
    Description: String
    FeatureFlagOwner: String
    IsArchived: Boolean
  }
  class AppConfig {
    Key: String
    Value: String
    Environment: String
    IsSecret: Boolean
    IsArchived: Boolean
  }
}

%% ========== External ==========
class Account

%% ---------- Associations (左→右の流れを意識して宣言) ----------
%% Dir
DirOrg "0..1" --> "0..*" DirOrg : parent
DirMemberShip "0..*" --> "1" DirPerson : person
DirMemberShip "0..*" --> "1" DirOrg : org
DirMemberShip "0..*" --> "0..1" DirRole : role
DirOrgRoleApprove "0..*" --> "1" DirOrg : org
DirOrgRoleApprove "0..*" --> "1" DirRole : role

%% Admin
RequestViewer "0..*" --> "1" Account : grantedBy

%% Core
Request "0..*" --> "1" DirPerson : applicant
Request "0..*" --> "1" DirPerson : registrator
Request "1" *-- "0..*" Approval : approvals
Approval "0..*" --> "1" Account : actor
Approval "0..*" --> "0..1" RequestStep : atStep
Request "1" *-- "0..*" WfTask : tasks
WfTask "0..*" --> "1" Account : assignee
WfTask "0..*" --> "1" RequestStep : atStep
Request "1" *-- "0..*" RequestStep : steps
Request "1" *-- "0..*" RequestAttachment : attachments
Request "1" *-- "0..*" FieldValue : fieldValues
Request "1" *-- "0..*" FieldValueLine : fieldValueLines
Request "1" *-- "0..1" RouteResolution : resolution
Request "1" *-- "0..*" RequestViewer : viewers
Request "1" *-- "0..*" RequestManagerSlot : managerSlots

%% Route　
RouteDefinition "1" *-- "1..*" RouteRule : rules
RouteRule "1" *-- "1..*" RuleCondition : conditions
RouteRule "1" *-- "1..*" RouteStep : steps
RouteResolution "0..*" --> "1" RouteDefinition : definition
RouteResolution "0..1" --> "1" RouteRule : matchedRule
RuleCondition ..> FormRouteConditionAttrField : uses runtime

%% Forms
FormTemplate "1" *-- "0..*" FormSection : sections
FormSection "1" *-- "0..*" FormField : fields
FormTemplate "1" *-- "0..*" FormRouteConditionAttrField
FormTemplate "1" *-- "0..*" FormRouteStepAttrField
FormRouteStepAttrField "1" *-- "0..*" RouteStep
FormTemplate "1" *-- "1" RouteDefinition

%% Notify
NotificationLog "0..*" --> "0..1" Request : request

%% Integration
QueueJob "1" *-- "0..*" QueueJobLog : logs
QueueJob "0..*" --> "0..1" Request : request
```
