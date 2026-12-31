# How each step is written in SysML

One example, a portable suction unit that clears a patient's airway. Together the blocks are one valid model in which
every finding is resolved, except the ones the last section names. Names, values and estimates are illustrative.

Copy the form, never the content. For a kind that is not here, read its definition in the installed packages
(`grep -rn "def <Kind>" node_modules/@memoarchitect/*/src`).

## Files

The project's folders name the layer or discipline. A new file is a package that imports `memo` and the packages it
refers to, and the entrypoint (`model/methodology/project.sysml`) imports it. Rules can miss findings in a file that the
entrypoint does not reach.

```text
// model/systems/product/assurance/risk/hazards.sysml
package suction_unit_risk {
    private import memo::*;
    private import suction_unit_requirements::*;
}
```

## Context: the system, its users, where it is used

```sysml
part def SuctionUnit specializes System {
    @MemoIdentity { :>> label = "Suction unit"; }
    attribute :>> systemBoundaryDescription = "The portable unit with its pump, canister, controls and battery. The suction catheter is not included.";

    part suctionControl : LogicalComponent :> component {
        attribute :>> responsibility = "Keep the vacuum at the level the user set";
        port vacuumStatusOut : VacuumStatusPort;
    }
    part userPanel : LogicalComponent :> component {
        attribute :>> responsibility = "Take the user's settings and tell the user when suction is too low";
        port vacuumStatusIn : ~VacuumStatusPort;
    }
    interface vacuumStatusLink : LogicalInterface connect suctionControl.vacuumStatusOut to userPanel.vacuumStatusIn;
}
part paramedic : User {
    attribute :>> actorKind = ActorKind::clinician;
    attribute :>> intendedTraining = "Trained in airway suction";
    attribute :>> impairmentConsiderations = "Wears gloves";
}
part ambulance : UseContext {
    attribute :>> careSetting = "Ambulance and scene of an emergency";
    attribute :>> connectedUse = false;
}
```

The two components, their ports and the interface belong to the logical steps. They are shown here because the logical
architecture is one tree: a component is declared inside the system it is part of.

## Operational: use case, workflow, scenario

```sysml
use case clearTheAirway : OperationalUseCase {
    attribute :>> useCaseKind = UseCaseKind::care;
    attribute :>> useCaseStatement = "Remove fluid from the patient's airway so that the patient can breathe.";
    subject :>> supportingSystem : SuctionUnit;
    actor operator = paramedic;
}
part airwaySuction : OperationalWorkflow {
    attribute :>> preCondition = "The unit is charged and a catheter is attached.";
    attribute :>> postCondition = "The airway is clear.";
    ref :>> useContext = ambulance;
    action clearWithSuction : OperativeScenario {
        attribute :>> scenarioKind = ScenarioKind::nominal;
        action setVacuum : OperativeAction {
            attribute :>> taskGoal = "The paramedic sets the vacuum level.";
        }
        action applySuction : OperativeAction {
            attribute :>> taskGoal = "The unit draws fluid from the airway.";
            perform suctionTheAirway.regulateVacuum;
        }
        first start then setVacuum;
        first setVacuum then applySuction;
        first applySuction then done;
    }
}
connection : RealizesUseCase connect airwaySuction to clearTheAirway;
```

## Requirements: need and requirement

```sysml
requirement noticeWeakSuction : Need {
    attribute :>> needKind = NeedKind::user;
    doc /* The paramedic needs to notice at once when suction becomes too weak. */
}
connection : HeldBy connect noticeWeakSuction to paramedic;
connection : Motivates connect noticeWeakSuction to clearTheAirway;

requirement warnOnLowVacuum : Requirement {
    attribute :>> requirementType = RequirementTypeKind::system;
    attribute :>> notation = RequirementNotationKind::ears;
    attribute :>> earsPattern = EarsPatternKind::eventDriven;
    attribute :>> obligation = ObligationKind::shall;
    attribute :>> acceptanceCriteria = "With the vacuum 20 % below the set level, the warning starts within 3 s.";
    doc /* When the vacuum is 20 % or more below the set level, the suction unit shall give an audible and a visible warning within 3 seconds. */
}
connection : DerivesFrom connect noticeWeakSuction to warnOnLowVacuum;
```

## Functional: functions, exchanges, chains

One parent function belongs to the system, and the other functions are declared inside it. A chain uses the functions
again; it does not declare new ones.

```sysml
item def VacuumLevel specializes InterfaceItem;

action suctionTheAirway : SystemFunction {
    action regulateVacuum : SystemFunction {
        out vacuumOut : VacuumLevel;
        action compareWithSetLevel : ComponentFunction;
        action drivePump : ComponentFunction;
        first compareWithSetLevel then drivePump;
    }
    action warnTheUser : SystemFunction { in vacuumIn : VacuumLevel; }
    action lowVacuumToWarning : FunctionalFlow {
        perform action regulate : SystemFunction :> suctionTheAirway.regulateVacuum;
        perform action warn : SystemFunction :> suctionTheAirway.warnTheUser;
        first start then regulate;
        first regulate then warn;
        first warn then done;
        flow measuredVacuum : FunctionalExchange from regulate.vacuumOut to warn.vacuumIn;
    }
}
#FunctionalRoot dependency from SuctionUnit to suctionTheAirway;
satisfy warnOnLowVacuum by suctionTheAirway.warnTheUser;
```

## Logical: port type, usage, allocation

Components and their interfaces are in the system definition above. Each function is allocated to one component.

```sysml
port def VacuumStatusPort specializes LogicalPort {
    out item vacuum : VacuumLevel;
}
part suctionUnit : SuctionUnit;
allocate suctionTheAirway.regulateVacuum to suctionUnit.suctionControl;
allocate suctionTheAirway.regulateVacuum.compareWithSetLevel to suctionUnit.suctionControl;
allocate suctionTheAirway.regulateVacuum.drivePump to suctionUnit.suctionControl;
allocate suctionTheAirway.warnTheUser to suctionUnit.userPanel;
```

## Implementation: software and hardware

```sysml
part suctionFirmware : SoftwareSystem {
    attribute :>> safetyClass = SafetyClassKind::C;
    part vacuumRegulation : SoftwareModule {
        attribute :>> moduleKind = ModuleKind::unit;
        attribute :>> safetyClass = SafetyClassKind::C;
        attribute :>> responsibility = "Compare the measured vacuum with the set level and drive the pump";
    }
}
part suctionHardware : PhysicalAssembly {
    attribute :>> responsibility = "Generate the vacuum and give the warning";
    part warningBuzzer : Actuator {
        attribute :>> patientContact = false;
    }
}
allocation : RealizedBy allocate suctionUnit to suctionFirmware;
allocation : RealizedBy allocate suctionUnit to suctionHardware;
allocation : RealizedBy allocate suctionUnit.suctionControl to suctionFirmware.vacuumRegulation;
allocation : RealizedBy allocate suctionUnit.userPanel to suctionHardware.warningBuzzer;

requirement detectLowVacuum : Requirement {
    attribute :>> requirementType = RequirementTypeKind::software;
    attribute :>> notation = RequirementNotationKind::ears;
    attribute :>> earsPattern = EarsPatternKind::eventDriven;
    attribute :>> obligation = ObligationKind::shall;
    attribute :>> acceptanceCriteria = "The warning signal is set within 1 s of a simulated vacuum 20 % below the set level.";
    doc /* When the measured vacuum is 20 % or more below the set level, the firmware shall set the warning signal within 1 second. */
}
connection : DerivesFrom connect warnOnLowVacuum to detectLowVacuum;
satisfy detectLowVacuum by suctionFirmware.vacuumRegulation;
part regulationPartition : IsolationBoundary {
    attribute :>> boundaryKind = "Memory partition";
    attribute :>> isolationMechanism = "Memory protection unit";
}
allocate suctionFirmware.vacuumRegulation to regulationPartition;
```

### User interface

```sysml
part suctionPanel : UserInterface {
    attribute :>> modality = "Small display with two buttons";
}
part lowVacuumMessage : UIElement {
    attribute :>> formKind = UIElementFormKind::textMessage;
    attribute :>> safetyClass = SafetyClassKind::C;
    attribute :>> labelText = "LOW VACUUM";
}
connection : ContainsPart connect suctionPanel to lowVacuumMessage;
allocation : RealizedBy allocate suctionUnit.userPanel to suctionPanel;
satisfy warnOnLowVacuum by lowVacuumMessage;
```

## Realization: what runs where

```sysml
part controllerProcessor : ProcessingNode {
    attribute :>> nodeKind = ProcessingNodeKind::microcontroller;
}
connection : ContainsPart connect suctionHardware to controllerProcessor;
part firmwareImage : SoftwareDeploymentUnit {
    attribute :>> unitKind = "firmware image";
}
allocation : PackagedIn allocate suctionFirmware.vacuumRegulation to firmwareImage;
allocation : DeployedOn allocate firmwareImage to controllerProcessor;
```

## Risk: hazard, situation, harm, estimate, control, residual risk

```sysml
item insufficientSuction : Hazard {
    attribute :>> hazardType = HazardTypeKind::mechanicalFailure;
    attribute :>> severity = SeverityKind::critical;
}
connection : HazardArisesIn connect insufficientSuction to airwaySuction.clearWithSuction;
connection : ScopedTo connect insufficientSuction to suctionUnit;
item airwayStaysBlocked : HazardousSituation {
    attribute :>> exposedPersons = "Patient";
    attribute :>> operatingCondition = "Suction is too weak and the paramedic has not noticed.";
}
item hypoxia : Harm {
    attribute :>> clinicalImpact = "Lack of oxygen that can cause permanent injury";
    attribute :>> severity = SeverityKind::critical;
}
connection : TracesRisk connect insufficientSuction to airwayStaysBlocked;
connection : LeadsToHarm connect airwayStaysBlocked to hypoxia;

part riskMatrix : RiskMatrix {
    attribute :>> acceptabilityThresholds = "As defined in the risk management plan";
}
part hypoxiaRisk : Risk {
    attribute :>> probabilityEstimate = ProbabilityKind::occasional;
    attribute :>> severityEstimate = SeverityKind::critical;
    attribute :>> riskLevel = CriticalityKind::high;
    attribute :>> acceptability = RiskAcceptabilityKind::unacceptable;
    attribute :>> estimationBasis = "Illustrative";
}
connection : EstimatedFor connect hypoxiaRisk to hypoxia;
connection : AssessedAgainst connect hypoxiaRisk to riskMatrix;

part lowVacuumWarning : RiskControlMeasure {
    attribute :>> controlKind = RiskControlKind::alarm;
    attribute :>> implementationKind = RiskControlImplementationKind::softwareDesign;
}
connection : Mitigates connect lowVacuumWarning to insufficientSuction {
    attribute :>> mitigationKind = MitigationKind::hazard;
}
connection : ControlImplementedBy connect lowVacuumWarning to suctionFirmware.vacuumRegulation;
connection : DerivesFrom connect insufficientSuction to warnOnLowVacuum;

part remainingHypoxiaRisk : ResidualRisk {
    attribute :>> probabilityEstimate = ProbabilityKind::remote;
    attribute :>> severityEstimate = SeverityKind::critical;
    attribute :>> riskLevel = CriticalityKind::medium;
    attribute :>> acceptability = RiskAcceptabilityKind::alarp;
    attribute :>> estimationBasis = "Illustrative";
}
connection : EstimatedFor connect remainingHypoxiaRisk to hypoxia;
connection : AssessedAgainst connect remainingHypoxiaRisk to riskMatrix;
connection : ReducedBy connect remainingHypoxiaRisk to lowVacuumWarning;
part overallResidualRisk : OverallResidualRiskEvaluation;
connection : EvaluatedIn connect remainingHypoxiaRisk to overallResidualRisk;
```

## Human factors: use environment and use error

```sysml
part movingAmbulance : UseEnvironment {
    attribute :>> lighting = "Dim to bright daylight";
    attribute :>> noise = "Up to 85 dB with the siren on";
    attribute :>> mobility = "Vehicle in motion";
}
part vacuumSetTooLow : UseError {
    attribute :>> errorCategory = UseErrorCategoryKind::actionCategory;
    attribute :>> severity = SeverityKind::critical;
}
connection : CommitsUseError connect airwaySuction.clearWithSuction.setVacuum to vacuumSetTooLow;
connection : Causes connect vacuumSetTooLow to insufficientSuction {
    attribute :>> causeKind = CauseKind::useErrorLeadsToHazard;
}
```

## Cybersecurity: asset, threat, mitigation

```sysml
part firmwareAsset : CybersecurityAsset {
    attribute :>> assetKind = AssetKind::software;
    attribute :>> integrityNeed = SecurityNeedKind::high;
    attribute :>> safetyRelevant = true;
}
part replacedFirmware : Threat {
    attribute :>> threatCategory = ThreatCategoryKind::tampering;
    attribute :>> attackVector = "Service connector inside the battery compartment";
}
connection : ThreatenedBy connect firmwareAsset to replacedFirmware;
part signedFirmware : CyberMitigation {
    attribute :>> controlKind = RiskControlKind::protectiveMeasure;
    attribute :>> implementationKind = RiskControlImplementationKind::softwareDesign;
    attribute :>> securityMechanism = "The unit starts only firmware with a valid signature";
}
connection : Mitigates connect signedFirmware to replacedFirmware {
    attribute :>> mitigationKind = MitigationKind::threat;
}
connection : ControlImplementedBy connect signedFirmware to controllerProcessor;
requirement startOnlySignedFirmware : Requirement {
    attribute :>> requirementType = RequirementTypeKind::system;
    attribute :>> concernKind = ConcernKind::cybersecurity;
    attribute :>> notation = RequirementNotationKind::ears;
    attribute :>> earsPattern = EarsPatternKind::unwantedBehavior;
    attribute :>> obligation = ObligationKind::shall;
    attribute :>> acceptanceCriteria = "The unit does not start with firmware whose signature is invalid.";
    doc /* If the firmware signature is invalid, then the suction unit shall not start. */
}
connection : DerivesCyberRequirement connect replacedFirmware to startOnlySignedFirmware;
connection : DerivesFrom connect replacedFirmware to startOnlySignedFirmware;
satisfy startOnlySignedFirmware by controllerProcessor;
```

## Verification and validation

A case that is planned has no evidence and no result. Add `MemoEvidence` only for a record that exists.

```sysml
verification lowVacuumWarningTest : VerificationCase {
    attribute :>> methodKind = MemoVerificationMethodKind::test;
    attribute :>> acceptanceCriteria = "With the vacuum 20 % below the set level, the warning starts within 3 s.";
    subject verified : Base::Anything[*] = (suctionTheAirway.warnTheUser, lowVacuumWarning);
    objective { verify warnOnLowVacuum; }
}
verification vacuumComparisonTest : VerificationCase {
    attribute :>> methodKind = MemoVerificationMethodKind::test;
    attribute :>> acceptanceCriteria = "The warning signal is set within 1 s of a simulated vacuum 20 % below the set level.";
    subject verified : Base::Anything[*] = (suctionFirmware.vacuumRegulation);
    objective { verify detectLowVacuum; }
}
verification firmwareSignatureTest : VerificationCase {
    attribute :>> methodKind = MemoVerificationMethodKind::test;
    attribute :>> acceptanceCriteria = "The unit does not start with firmware whose signature is invalid.";
    subject verified : Base::Anything[*] = (signedFirmware);
    objective { verify startOnlySignedFirmware; }
}
verification suctionInAmbulance : ValidationCase {
    attribute :>> validationMethod = ValidationMethodKind::summativeUsabilityTest;
    attribute :>> userParticipation = "Paramedics wearing gloves, in a moving ambulance";
    attribute :>> acceptanceCriteria = "Each participant notices weak suction and restores it.";
}
connection : Validates connect noticeWeakSuction to suctionInAmbulance;
```

## Release

Add a record only for a release that exists or is planned, with the numbers the user gives.

```sysml
part suctionUnitRevA : ReleaseRecord {
    attribute :>> partNumber = "SU-100";
    attribute :>> revision = "A";
}
#ReleaseOf dependency from suctionUnitRevA to SuctionUnit;
```

### The findings that stay

Until the tests have run, `memo validate` warns that these cases have no evidence (CR-MED-032). That is the true state of the
work. Never add a record to make a warning go away.
