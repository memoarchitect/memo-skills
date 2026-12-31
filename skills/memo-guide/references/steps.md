# The steps: what to ask, create and review

One entry for each modeling step of MEMO 2.0. The name in brackets is the step's name in the packages, where its
objective, criteria and rules are. The SysML form is in [patterns.md](patterns.md), under the same headings.

Work on a step that has no entry here, such as one of the project's own methodology, in the same way: ask for what its
`objectiveDescription` and `exitCriteria` need.

## Context

### Name the users (`stepSysUsers`)

- **Ask:** Who operates the device, and who sets it up, cleans it and services it? What training do they have, and what could limit them, such as gloves or poor eyesight? Does the patient or a lay person use it?
- **Create:** A `User` for each user group, with its `actorKind`, training and limits. If the system does not exist yet, declare it first as a `System` with its boundary.
- **Review:** Each user group differs from the others in training, tasks or limits. The patient is a user only when the patient operates the device.

### Describe where it is used (`stepSysUseContext`)

- **Ask:** Where is the device used: which care setting, and in which countries? Which other systems is it connected to? Is it carried or moved between places during use?
- **Create:** A `UseContext` for each place, with its `careSetting`.
- **Review:** The places of use agree with the intended use statement.

## Operational

### State what the system is used for (`stepSysOperational`)

- **Ask:** What does a user want to have achieved when they use the device? Which uses are there besides treatment or diagnosis, such as setup, cleaning and service?
- **Create:** An `OperationalUseCase` for each use, with its `useCaseStatement`, its system as subject and its user as actor.
- **Review:** Each use case names a result a user wants, not a feature or a screen of the device.

### Analyse the work in workflows (`stepSysWorkflows`)

- **Ask:** For each use case, who takes part, where, and with what equipment? What must be true before the work starts, and when is it finished?
- **Create:** An `OperationalWorkflow` with what must be true before and after, and `RealizesUseCase` to its use case.
- **Review:** The workflow would still be true if the device were built differently.

### Step through the work in scenarios (`stepSysScenarios`)

- **Ask:** What happens first, and then what, when everything goes well? Who does each step? Where can the work take another path, such as an alarm, an interruption or an empty battery?
- **Create:** An `OperativeScenario` inside its workflow, with one `OperativeAction` for each step, in order. Start with the nominal one.
- **Review:** Each step has one performer and one action. The device appears as a whole, without its inner parts.

## Requirements

### State the user needs (`stepSysNeeds`)

- **Ask:** What does each user group need from the device, in their own words? Where does the need come from: an interview, a complaint, a standard, a similar device?
- **Create:** A `Need` that is `HeldBy` its user and `Motivates` its use case.
- **Review:** A need says what a user must be able to do or be protected from. It names no solution and no design value.

### Write the requirements (`stepSysRequirements`)

- **Ask:** What must the device do to meet each need, under which condition, and how well? How would you see that it does: which value, tolerance and time limit? Which requirements come from a hazard or a standard instead of a need?
- **Create:** A `Requirement` with one EARS sentence and its acceptance criteria. `DerivesFrom` connects the need or hazard to the requirement.
- **Review:** Each requirement states one thing that a test, analysis, inspection or demonstration can decide. Every number has a unit and a source.

## Functional

### Name the system functions (`stepSysFunctional`)

- **Ask:** What must the device do, stated as verb and object, such as 'measure airway pressure'? Which of these does it do all the time, and which only on request or in a fault?
- **Create:** One parent `SystemFunction` for the system, with the other functions inside it. A function satisfies the requirement it meets.
- **Review:** Each function says what is done, not which component or technology does it.

### Describe what the functions exchange (`stepSysFunctionalExchanges`)

- **Ask:** What does each function need to start, and where does that come from? What does it produce, and who uses it?
- **Create:** An `out` on the function that produces and an `in` on the function that uses, typed by an `InterfaceItem`.
- **Review:** Each exchange names what passes, such as a pressure value, not the wire or message that carries it.

### Chain the functions end to end (`stepSysFunctionalChains`)

- **Ask:** Which functions run, in which order, from the first input to the result the user sees? How long may the whole path take, and is it relevant for safety?
- **Create:** A `FunctionalFlow` that performs existing functions in order, with a `FunctionalExchange` between them.
- **Review:** Each chain starts at an input from outside the device and ends at a result outside it.

## Logical

### Name the logical components (`stepSysLogical`)

- **Ask:** Which responsibilities belong together, and which must stay apart? Which part would you still name if the technology changed?
- **Create:** A `LogicalComponent` with its `responsibility`, declared inside its system.
- **Review:** Each component is named by its responsibility, not by a product, a chip or a programming language.

### Define component functions (`stepSysComponentFunctions`)

- **Ask:** What does this component do to carry out its share of the system function? Is that done in software or in hardware?
- **Create:** A `ComponentFunction` inside the system function it is part of.
- **Review:** Each component function has one parent function and one component. If two components do it, it is two functions.

### Give each function to a component (`stepSysLogicalAllocation`)

- **Ask:** Which component performs this function? Does any function need two components, and can it be divided?
- **Create:** One native `allocate` from each function to its component.
- **Review:** No component carries functions that have nothing to do with each other.

### Connect the components (`stepSysLogicalInterfaces`)

- **Ask:** Which components exchange something, and what? Which of these exchanges leave the device?
- **Create:** A port type that specializes `LogicalPort`, a port on both components, and a `LogicalInterface` that connects them.
- **Review:** Each connection carries an exchange that the functional flows already show.

### Describe how they interact (`stepSysLogicalInteraction`)

- **Ask:** For this scenario, which component starts, and who answers? What happens when an answer is missing or late?
- **Create:** The item that passes, named on the port type, and the order of the messages for one scenario.
- **Review:** The messages follow the scenario from start to end, and each one uses an interface that exists.

### Mark segregation for risk control (`stepSysLogicalSegregation`)

- **Ask:** Which risk control works only when two parts cannot disturb each other? What could make both parts fail together, such as a shared power supply?
- **Create:** An `IsolationBoundary` that says how it isolates, with the separated parts allocated to it.
- **Review:** Each boundary names the risk control that relies on it.

## Implementation

### Realize the components in software (`stepSysSoftware`)

- **Ask:** Which components are realized in software, and what does a failure of each lead to? Which software do you buy or reuse, and in which version?
- **Create:** A `SoftwareSystem` with its modules and their safety class. `RealizedBy` connects a component to what realizes it.
- **Review:** The software safety class follows from the possible harm, not from the size or difficulty of the software.

### Realize the components in hardware (`stepSysHardware`)

- **Ask:** Which components are realized in hardware, and which assemblies do you buy? Which parts touch the patient, where on the body, and for how long?
- **Create:** A `PhysicalAssembly` with its parts, and `RealizedBy` from the component.
- **Review:** Each part realizes a component. A part that realizes nothing is either missing its component or not needed.

### Lay out the user interface (`stepSysUserInterface`)

- **Ask:** What must the user see, hear and set, and in which situation? Which information must be visible at all times, and which alarms are there?
- **Create:** A `UserInterface`, and a `UIElement` for each thing the user sees or operates, tied to a requirement or an action.
- **Review:** Each screen supports a step of a scenario.

## Realization

### Place the processing nodes (`stepSysAssembly`)

- **Ask:** Which processors does the device have, and what connects them? Does any of them have to meet a time limit?
- **Create:** A `ProcessingNode`, contained in its assembly.
- **Review:** Each processor belongs to a hardware assembly that is already declared.

### Deploy the software onto its hardware (`stepSysDeployment`)

- **Ask:** Which software runs on which processor? How is the software installed and updated, and how is its integrity checked?
- **Create:** A `SoftwareDeploymentUnit`. The module is `PackagedIn` the unit, and the unit is `DeployedOn` a node.
- **Review:** Software that must be independent does not share a processor without a stated reason.

## Risk

### Identify the hazards (`stepSysRisk`)

- **Ask:** At each step of the scenario, what could hurt the patient, the user or a bystander? What happens when the device does nothing, does too much, or does it at the wrong time? Which hazards are known from similar devices, complaints or a standard?
- **Create:** A `Hazard` with `HazardArisesIn` to its scenario and `ScopedTo` to its system.
- **Review:** A hazard is a source of harm. A failure, a use error or an injury is not a hazard: it is a cause of one or the harm that follows.

### Describe how harm happens (`stepSysHarm`)

- **Ask:** Who is exposed to the hazard, and in which circumstances? Which injury or damage can follow, and how serious is it?
- **Create:** A `HazardousSituation` and a `Harm`. `TracesRisk` connects the hazard to the situation, and `LeadsToHarm` the situation to the harm.
- **Review:** The situation describes a person being exposed. The harm describes the injury. The two do not say the same thing.

### Estimate the risk (`stepSysRiskEstimate`)

- **Ask:** Which risk matrix does your risk management plan define? How likely is the harm, how severe is it, and what is the estimate based on?
- **Create:** A `Risk` that is `EstimatedFor` its harm and `AssessedAgainst` the `RiskMatrix`, with the basis of the estimate.
- **Review:** Each estimate names its basis. An assistant proposes no probability or acceptability as decided: the responsible person does.

### Decide the controls (`stepSysRiskControls`)

- **Ask:** Can the design remove the hazard? If not, can a protective measure stop it? If not, what must the user be told? Where in the design does the control work? Can the control itself cause a new hazard?
- **Create:** A `RiskControlMeasure` that `Mitigates` the hazard, is `ControlImplementedBy` the part that does it, and leads to a requirement.
- **Review:** Controls are considered in the order of ISO 14971: safe design, protective measure, information for safety. A warning alone needs a reason.

### Evaluate residual risk (`stepSysResidualRisk`)

- **Ask:** With the controls in place, how likely and how severe is the harm now? Is what remains acceptable by the criteria of your risk management plan, and who decides that?
- **Create:** A `ResidualRisk` that is `ReducedBy` its controls and `EvaluatedIn` the overall evaluation.
- **Review:** The estimate relies only on controls that are verified or planned to be verified.

## Human factors

### Describe the use environment (`stepSysUseEnvironment`)

- **Ask:** How bright, loud and busy is the place of use? What do users wear or hold, and how often are they interrupted?
- **Create:** A `UseEnvironment` with its light, noise and movement.
- **Review:** The conditions include the worst place the device is meant for, not only the usual one.

### Identify the use errors (`stepSysHumanFactors`)

- **Ask:** At each step, what could a user overlook, confuse, forget or do in the wrong order? Which use problems are known from similar devices? Which of these could lead to harm?
- **Create:** A `UseError`. The scenario step `CommitsUseError`, and the error `Causes` a hazard when it can lead to harm.
- **Review:** A use error describes what the user did or did not do. It does not blame the user.

## Cybersecurity

### Identify what can be attacked (`stepSysAssets`)

- **Ask:** What would an attacker want to read, change or stop? Which interfaces can be reached from outside, including service ports, updates and removable media?
- **Create:** A `CybersecurityAsset` with the protection it needs.
- **Review:** Each asset says whether losing it affects safety, privacy or both.

### Identify the threats (`stepSysSecurity`)

- **Ask:** How could someone read, change, imitate or stop this asset? What access does the attack need: network, nearby, or inside the device?
- **Create:** A `Threat` with its category and attack vector. The asset is `ThreatenedBy` it.
- **Review:** Each threat names what is attacked and through which interface.

### Mitigate the threats (`stepSysThreatMitigation`)

- **Ask:** What prevents the attack, and what notices it when it happens? Which component carries the mitigation? Can the mitigation get in the way of clinical use, such as a login in an emergency?
- **Create:** A `CyberMitigation` that `Mitigates` the threat, the part that implements it, and the requirement it leads to.
- **Review:** Each mitigation is something the design does. A policy or an instruction alone needs a reason.

## Verification and validation

### Write the verification cases (`stepSysVerification`)

- **Ask:** For each requirement and risk control, how will you show that it is met: test, analysis, inspection or demonstration? What is the result that passes, with its value and tolerance?
- **Create:** A `VerificationCase` with its method and acceptance criteria.
- **Review:** Someone who does not know the design could decide from the acceptance criteria whether the case passed.

### Give each case what it verifies (`stepSysVerificationTargets`)

- **Ask:** Which requirement, function, interface or control does this case verify? Is there a requirement that no case verifies?
- **Create:** The requirement in the objective of the case, and the function, module or control as its subject.
- **Review:** The case really tests what it is linked to, under the conditions the requirement states.

### Verify the risk controls (`stepSysControlVerification`)

- **Ask:** How will you show that the control is built in? How will you show that it reduces the risk?
- **Create:** A `VerificationCase` that has the risk control as a subject.
- **Review:** Both questions of ISO 14971 have an answer: the control is implemented, and it is effective.

### Validate the use (`stepSysValidation`)

- **Ask:** How will you show, with representative users, that each need is met? Which tasks are critical, and in which setting are they evaluated?
- **Create:** A `ValidationCase` that says who takes part, and `Validates` from the need to the case.
- **Review:** Validation involves intended users and the intended use. A test of a requirement is verification.

## Release

### Record a release (`stepSysRelease`)

- **Ask:** Which version is released, with which part number and revision? Which commit was it built from, and which findings are still open?
- **Create:** A `ReleaseRecord` with its revision and part number, and `#ReleaseOf` to the system.
- **Review:** Every open finding is resolved or has a recorded reason.

## Several systems that work together

Only for a model of several systems. Skip these steps for a single device.

### Declare the systems (`stepSosContext`)

- **Ask:** Which systems work together, and what is each one responsible for? Which of them do you make, and which do others supply?
- **Create:** A `SystemOfSystems` with the systems it is made of. Each `System` has one definition, used wherever it appears.
- **Review:** Each system is a product someone delivers. A department, a room or a person is not a system.

### Name the users and the people around them (`stepSosUsers`)

- **Ask:** Who uses the systems together, and in which role? Who is affected without using them, such as the patient or a bystander?
- **Create:** A `User` for each user group.
- **Review:** Each user group is a role, not a named person or a job title that only one hospital uses.

### State the clinical use cases (`stepSosUseCases`)

- **Ask:** Which clinical procedures do the systems serve together? For which indication is each procedure done?
- **Create:** A use case for each clinical procedure. The clinical kinds come with the add-on `@memoarchitect/extension-clinical`.
- **Review:** Each use case is a clinical procedure that would still make sense with other equipment.

### Analyse the clinical workflows (`stepSosOperational`)

- **Ask:** Who takes part in the procedure, and in which phases? What has to be ready before it starts, and when is it over?
- **Create:** A workflow for each clinical procedure, with its scenarios inside.
- **Review:** The workflow describes the clinical work, not how the systems do their part.

### Follow the functions across the systems (`stepSosFunctions`)

- **Ask:** What must the systems achieve together that none achieves alone? Which result does one system hand to another, and what is it used for there?
- **Create:** A `FunctionalFlow` whose functions belong to at least two systems.
- **Review:** Each chain crosses at least two systems. Work inside one system belongs in that system's functions.

### Define the interfaces between the systems (`stepSosArchitecture`)

- **Ask:** Which pairs of systems exchange data, energy or material? Who specifies each interface, and what happens when it fails?
- **Create:** A `LogicalInterface` between ports of the two systems, as between components.
- **Review:** Each interface has one owner, and both systems use the same definition of it.

### Identify the hazards of the systems together (`stepSosHazards`)

- **Ask:** What can go wrong only because the systems are used together? What happens when one system stops, is late or sends a wrong value?
- **Create:** A `Hazard` that is `ScopedTo` the system of systems, with its control.
- **Review:** A hazard that one system can cause alone is recorded for that system, not here.
