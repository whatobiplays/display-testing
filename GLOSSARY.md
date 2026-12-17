# Display Testing Glossary

Canonical language for the handheld display-quality evaluation domain. These terms describe the work and its evidence, not implementation mechanisms.

## Evaluation

**Device**:
The specific physical handheld whose panel and display behavior are being evaluated.

**Session**:
One evaluation of a device under a fixed test protocol and documented system baseline. A session can contain multiple picture presets and their associated mode runs.
_Avoid_: One session per picture preset

**Picture Preset**:
A user-selectable or factory-default display-processing configuration, such as a color or image preset. It is distinct from resolution and refresh timing.
_Avoid_: Display mode when referring to color presets

**Preset Screening**:
A shortened, comparable color measurement of each selectable picture preset used to choose which preset merits full evaluation; it is not itself a complete mode run.

**Screening Tie**:
Two or more picture presets whose measured screening accuracy differences do not exceed supported measurement uncertainty; no accuracy ranking is asserted between those presets.

**Timing Mode**:
An observed physical display configuration that includes resolution and refresh rate. A test block can require a particular timing mode independently of its picture preset.
_Avoid_: Picture preset

**Mode Run**:
The group of test blocks and evidence collected for one picture preset within a session. Preset screening and full evaluation are distinct forms of mode-run work.

**Comparison Operand**:
One specifically identified session and its intended picture-preset mode run or result, selected for one side of a comparison.
_Avoid_: Assuming a session has only one metric result or comparing whichever run was indexed last

**Measurement Run**:
One independently initiated instrument-measurement execution, potentially spanning several test patches within one block. It is distinct from the picture-preset scope of a mode run.
_Avoid_: Mode run when referring to an engine start

**Block**:
The smallest independently executable and independently retakable test unit within an evaluation.
_Avoid_: Entire session retake for one failed block

**Attempt**:
One execution of a block, with its own outcome and evidence. A retake is a new attempt rather than an overwrite.

**Retake**:
A new independently authorized physical measurement or capture attempt after an earlier attempt was rejected or needs repetition. It is not an idempotent retry of an already accepted command.
_Avoid_: Automatic retry without a new operator decision

**Interruption Context**:
The preserved unfinished work of a session when it pauses or crashes, including which attempt, evidence and obligations remain unresolved.
_Avoid_: Treating reconfirmation as permission to skip unfinished work

**Test Protocol**:
An immutable versioned definition of test blocks, patterns, conditions, and acceptance rules.
_Avoid_: Control protocol

**Control Protocol**:
The versioned contract for host-to-device commands, acknowledgements, and capability evidence.
_Avoid_: Test protocol

## Evidence

**Artifact Blob**:
Immutable bytes identified by their content; the same bytes may be referenced in several evaluations.

**Evidence Record**:
A session- or block-scoped assertion linking artifact bytes to their origin, context, validation, and acceptance outcome.
_Avoid_: Treating a content hash as an entire evidence record

**Source Evidence**:
The original retained observation or capture before it is accepted as support for a result.

**Accepted Evidence**:
Source evidence validated and approved for a particular block or claim, retaining its original bytes and context.

**Capture Disposition**:
The documented decision to retain an original capture for accepted analysis or discard its unusable source after rejection while preserving the rejection history.
_Avoid_: Deleting an attempt

**Technically Valid Capture**:
A capture that satisfies the required camera, timing, geometry, and synchronization criteria, regardless of whether the measured panel performs well or poorly.
_Avoid_: Successful panel, sharpest image

**Pursuit Pass**:
One physical camera/slider movement using a particular motion pattern, refresh rate, and pursuit method. It may produce one exposure or several burst images; each resulting image is assessed for technical validity independently.
_Avoid_: Treating movement count as the number of valid images

**Camera Burst**:
Multiple image files recorded during a single physical camera/slider pursuit pass. The number of image files is not necessarily the number of independent physical movements.
_Avoid_: Treating multiple burst frames as proof of multiple independent passes

**Pursuit Capture Group**:
Images acquired under the same versioned motion pattern, actual refresh rate, and qualified pursuit method and conditions. At least one independently technically valid image satisfies the group's image-count gate; quantitative claims also require independent method, rig, and analysis qualification.
_Avoid_: Counting rejected or unresolved marginal images as valid, or treating one valid image as proof of repeatability

**Acquisition Order**:
The documented chronological sequence in which camera exposures were actually taken, including individual frames of a burst. It is distinct from the order files are imported or validated.
_Avoid_: Using import, file-listing, or validation-completion order as capture chronology

**Pursuit Representative**:
The one technically valid source image chosen to illustrate a pursuit capture group using the approved, reproducible selection rule. Being representative is not a claim that the image is sharpest or statistically typical.
_Avoid_: Selecting whichever image makes a panel look most favorable

**External Presentation Interval**:
An explicitly authorized test interval during which an independent browser or external program, rather than the lab's native renderer, displays the test stimulus. Its observations require separate provenance and qualification evidence.
_Avoid_: Treating an external browser as a managed render lease

**Live Test Source**:
A remotely supplied test page whose exact deployed implementation can change independently of the lab's versioned test protocol.
_Avoid_: Treating a recorded URL as an immutable binary version or content hash

**Partial Result Set**:
An exportable set of accepted findings from an incomplete evaluation, explicitly distinguished from a fully qualified SDR evaluation.

**Derived Output**:
A reproducible result generated from identified source or accepted evidence under a documented transformation.

**Qualification**:
A recorded determination that a device, renderer, method, or equipment configuration meets defined evidence requirements; software conformance alone does not establish physical qualification.

## Control

**Render Lease**:
Exclusive temporary authority to control a device's measurement surface during a session.

**Operator Gate**:
An explicit human authorization required before an action whose safety or correctness cannot be established by automation alone.

**Restoration**:
The process of returning controlled device state to its documented pre-test condition and verifying the observed outcome.

**Cleanup Obligation**:
Outstanding restoration or safe-release work that remains actionable when measurement work has stopped or failed.

**Restoration Status**:
The independently recorded outcome of returning controlled device properties to their pre-test condition; it is not inferred from measurement completion, failure, or abortion.

**Deferred Restoration**:
An acknowledged, unresolved obligation to restore one device later, permitting separate device work only after shared resources are confirmed safe.
_Avoid_: Restored, cleanup completed

**Operator Override**:
A reasoned operator authorization for a documented procedural deviation that cannot turn technically invalid evidence into valid quantitative evidence.
