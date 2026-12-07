# Migrating from Open LoadFlow 2.4.0 to 3.0.0

Version 3.0.0 restructures the project into several Maven modules under the new name **PowSyBl Network Analysis** (`powsybl-network-analysis`), moves the network model and equation system classes to new packages, and includes the changes merged since 2.4.0.

If you only use Open LoadFlow through the PowSyBl APIs (`LoadFlow`, `SecurityAnalysis`, `SensitivityAnalysis`) with `OpenLoadFlowParameters`, you will most likely only need to [upgrade powsybl-core](#1-dependencies) and [update two enum imports](#3-openloadflowparameters).

If you use the internal API (`LfNetwork`, equation system, custom solvers, outer loops or post-processors), read the whole guide.

---

## Contents
1. [Dependencies](#1-dependencies)
2. [Java packages](#2-java-packages)
3. [OpenLoadFlowParameters](#3-openloadflowparameters)
4. [Renamed and removed classes](#4-renamed-and-removed-classes)
5. [Internal API changes](#5-internal-api-changes)
6. [Reports](#6-reports)
7. [Test code](#7-test-code)
8. [Behavior changes](#8-behavior-changes)
9. [Links](#9-links)

---

## 1. Dependencies

### powsybl-core
3.0.0 requires **powsybl-core 7.5.0** (2.4.0 used 7.4.0). Java 21 is still required.

### Open LoadFlow artifact
The artifact keeps its name. If you depend on the load flow, security analysis or sensitivity analysis providers, only change the version:

```xml
<dependency>
    <groupId>com.powsybl</groupId>
    <artifactId>powsybl-open-loadflow</artifactId>
    <version>3.0.0</version>
</dependency>
```

The new modules come in transitively:

| Artifact                | Content                                                                            |
| ----------------------- | ---------------------------------------------------------------------------------- |
| `powsybl-na-commons`    | Utilities (`com.powsybl.na.commons`)                                               |
| `powsybl-na-graph`      | Graph connectivity algorithms (`com.powsybl.na.graph`)                             |
| `powsybl-na-network`    | Network model: `LfNetwork`, `LfBus`, `LfBranch`… (`com.powsybl.na.network`)        |
| `powsybl-na-equations`  | Equation system, AC and DC equations (`com.powsybl.na.equations`)                  |
| `powsybl-na-test`       | Test networks and test utilities (`com.powsybl.na.test`)                           |
| `powsybl-open-loadflow` | Load flow, security analysis and sensitivity analysis (`com.powsybl.openloadflow`) |

If your code only needs the network model or the equation system, you can depend on `powsybl-na-network` or `powsybl-na-equations` alone.

### Managing versions with the BOM
The parent POM `com.powsybl:powsybl-network-analysis` lists all these artifacts and can be imported as a BOM:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.powsybl</groupId>
            <artifactId>powsybl-network-analysis</artifactId>
            <version>3.0.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### Removed transitive dependency
`slf4j-toys` is no longer a compile dependency of `powsybl-open-loadflow`: only a test used it. If your application uses it, declare it yourself.

---

## 2. Java packages

The network model, the graph algorithms, the equation system and the utilities move from `com.powsybl.openloadflow` to `com.powsybl.na`. The load flow, security analysis and sensitivity analysis code keeps its packages.

| 2.4.0                                                | 3.0.0                                                |
| ---------------------------------------------------- | ---------------------------------------------------- |
| `com.powsybl.openloadflow.util.*` (except `util.mt`) | `com.powsybl.na.commons.*`                           |
| `com.powsybl.openloadflow.graph..`                   | `com.powsybl.na.graph..`                             |
| `com.powsybl.openloadflow.network..`                 | `com.powsybl.na.network..`                           |
| `com.powsybl.openloadflow.NetworkVariantPool`        | `com.powsybl.na.network.impl.NetworkVariantPool`     |
| `com.powsybl.openloadflow.equations.*`               | `com.powsybl.na.equations.*`                         |
| `com.powsybl.openloadflow.ac.equations..`            | `com.powsybl.na.equations.ac..`                      |
| `com.powsybl.openloadflow.dc.equations.*`            | `com.powsybl.na.equations.dc.*`                      |
| `com.powsybl.openloadflow.adm.*`                     | `com.powsybl.na.equations.adm.*`                     |
| `com.powsybl.openloadflow.test..` (test-jar)         | `com.powsybl.na.test..` (`powsybl-na-test` artifact) |

`..` means the package and its sub-packages, e.g. `network.impl` becomes `com.powsybl.na.network.impl`.

**Unchanged packages:** `com.powsybl.openloadflow` (e.g. `OpenLoadFlowProvider`, `OpenLoadFlowParameters`), `ac` (except `ac.equations`), `ac.solver`, `ac.outerloop`, `dc` (except `dc.equations`), `dc.fastdc`, `lf..`, `sa..`, `sensi..` and `util.mt`.

A few classes also moved within `com.powsybl.openloadflow`, or to a different `na` package than the table suggests. See [section 4](#4-renamed-and-removed-classes).

**Code typically affected:** `LfNetworkLoaderPostProcessor` plugins, custom `AcSolver`/`AcSolverFactory` implementations, custom outer loops, and code that builds an `LfNetwork` or uses the equation system.

### Updating imports in bulk
The package mapping is regular, so a search and replace on your sources gets you most of the way. Apply the more specific rules first:

```bash
find . -name '*.java' -exec sed -i -E \
  -e 's/com\.powsybl\.openloadflow\.ac\.equations/com.powsybl.na.equations.ac/g' \
  -e 's/com\.powsybl\.openloadflow\.dc\.equations/com.powsybl.na.equations.dc/g' \
  -e 's/com\.powsybl\.openloadflow\.adm\./com.powsybl.na.equations.adm./g' \
  -e 's/com\.powsybl\.openloadflow\.equations\./com.powsybl.na.equations./g' \
  -e 's/com\.powsybl\.openloadflow\.network\./com.powsybl.na.network./g' \
  -e 's/com\.powsybl\.openloadflow\.graph\./com.powsybl.na.graph./g' \
  -e 's/com\.powsybl\.openloadflow\.test\./com.powsybl.na.test./g' \
  -e 's/com\.powsybl\.openloadflow\.NetworkVariantPool/com.powsybl.na.network.impl.NetworkVariantPool/g' \
  -e '/util\.mt\./! s/com\.powsybl\.openloadflow\.util\./com.powsybl.na.commons./g' \
  {} +
```

Then fix the remaining compilation errors with [section 4](#4-renamed-and-removed-classes), and re-sort your imports if you use a checkstyle import order rule.

---

## 3. OpenLoadFlowParameters

Parameter names, default values and the configuration file format (`open-loadflow-default-parameters`) are **unchanged**.

Two enums moved from `OpenLoadFlowParameters` to `LfNetworkParameters`:

| 2.4.0                                                               | 3.0.0                                                                                   |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `OpenLoadFlowParameters.ReactiveRangeCheckMode`                     | `com.powsybl.na.network.LfNetworkParameters.ReactiveRangeCheckMode`                     |
| `OpenLoadFlowParameters.FictitiousGeneratorVoltageControlCheckMode` | `com.powsybl.na.network.LfNetworkParameters.FictitiousGeneratorVoltageControlCheckMode` |

The setters keep their names, only the parameter type changes:

```java
// 2.4.0
parametersExt.setReactiveRangeCheckMode(OpenLoadFlowParameters.ReactiveRangeCheckMode.TARGET_P);

// 3.0.0
import com.powsybl.na.network.LfNetworkParameters;
parametersExt.setReactiveRangeCheckMode(LfNetworkParameters.ReactiveRangeCheckMode.TARGET_P);
```

The other nested enums (`SlackDistributionFailureBehavior`, `VoltageInitModeOverride`, `TransformerVoltageControlMode`, `ShuntVoltageControlMode`, `PhaseShifterControlMode`, `ReportedFeatures`, `LowImpedanceBranchMode`) are still in `OpenLoadFlowParameters`.

---

## 4. Renamed and removed classes

On top of the package changes of [section 2](#2-java-packages):

| 2.4.0                                                                                              | 3.0.0                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `com.powsybl.openloadflow.ac.AcloadFlowEngine`                                                     | `com.powsybl.openloadflow.ac.AcLoadFlowEngine`                                                                                                         |
| `com.powsybl.openloadflow.network.LfDcLine`                                                        | `com.powsybl.na.network.LfDcBranch`                                                                                                                    |
| `com.powsybl.openloadflow.network.impl.AbstractLfDcLine`                                           | `com.powsybl.na.network.impl.AbstractLfDcBranch`                                                                                                       |
| `com.powsybl.openloadflow.network.impl.DcComponentValidator`                                       | `com.powsybl.na.network.LfDcComponentValidator`                                                                                                        |
| `com.powsybl.openloadflow.ac.equations.dcnetwork.AbstractClosedDcLineFlowEquationTerm`             | `com.powsybl.na.equations.ac.dcnetwork.AbstractClosedDcBranchFlowEquationTerm`                                                                         |
| `com.powsybl.openloadflow.ac.equations.dcnetwork.ClosedDcLineSide{1,2}{Current,Power}EquationTerm` | `com.powsybl.na.equations.ac.dcnetwork.ClosedDcBranchSide{1,2}{Current,Power}EquationTerm`                                                             |
| `com.powsybl.openloadflow.sa.LimitScalingManager`                                                  | `com.powsybl.na.network.LimitScalingManager`                                                                                                           |
| `com.powsybl.openloadflow.lf.AbstractEquationSystemUpdater`                                        | `com.powsybl.na.equations.AbstractEquationSystemUpdater`                                                                                               |
| `com.powsybl.openloadflow.util.Derivable`                                                          | `com.powsybl.na.equations.Derivable`                                                                                                                   |
| `com.powsybl.openloadflow.network.util.ActivePowerDistribution`                                    | `com.powsybl.openloadflow.lf.util.ActivePowerDistribution`                                                                                             |
| `com.powsybl.openloadflow.network.util.GenerationActivePowerDistributionStep`                      | `com.powsybl.openloadflow.lf.util.GenerationActivePowerDistributionStep`                                                                               |
| `com.powsybl.openloadflow.network.util.LoadActivePowerDistributionStep`                            | `com.powsybl.openloadflow.lf.util.LoadActivePowerDistributionStep`                                                                                     |
| `com.powsybl.openloadflow.network.util.ParticipatingElement`                                       | `com.powsybl.openloadflow.lf.util.ParticipatingElement`                                                                                                |
| `com.powsybl.openloadflow.util.Reports`                                                            | Split into `com.powsybl.openloadflow.lf.util.LfReports` (load flow reports) and `com.powsybl.na.network.util.NetworkReports` (network loading reports) |
| `com.powsybl.openloadflow.util.report.PowsyblOpenLoadFlowReportResourceBundle`                     | `com.powsybl.openloadflow.lf.PowsyblOpenLoadFlowReportResourceBundle`                                                                                  |
| `com.powsybl.openloadflow.OpenLoadFlowReportConstants`                                             | Removed; the constants are in `NetworkReports` and `LfReports`                                                                                         |

The DC network classes and methods changed from "DC line" to "DC branch" because DC switches are now supported (see [section 5](#5-internal-api-changes)).

---

## 5. Internal API changes

These only affect code that uses the internal model or equation system.

### `LfNetwork`
| 2.4.0                 | 3.0.0                     |
| --------------------- | ------------------------- |
| `addDcLine(LfDcLine)` | `addDcBranch(LfDcBranch)` |
| `getDcLines()`        | `getDcBranches()`         |
| `getDcLine(int)`      | `getDcBranch(int)`        |

### `AcEquationType`
Branch target equations now have one value per side:

| 2.4.0             | 3.0.0                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------- |
| `BRANCH_TARGET_P` | `BRANCH_TARGET_P1`, `BRANCH_TARGET_P2`, or `AcEquationType.branchTargetP(TwoSides side)` |
| `BRANCH_TARGET_Q` | `BRANCH_TARGET_Q1`, `BRANCH_TARGET_Q2`, or `AcEquationType.branchTargetQ(TwoSides side)` |

### `LfGenerator`
- `GeneratorControlType` has a new value `REACTIVE_POWER_PER_ACTIVE_POWER` (tan φ regulation). Update exhaustive `switch` statements on this enum.
- New abstract method `boolean hasReactivePowerPerActivePowerControl()`. Custom `LfGenerator` implementations must implement it.

### `JacobianMatrix` and `EquationSystem`
New members, added in a backward compatible way:
- the `JacobianMatrix(EquationSystem, MatrixFactory, boolean invalidateValuesWhenStateUpdate)` constructor;
- `JacobianMatrix.onEquationTermConstantsChanged()` and `JacobianMatrix.checkSquare()`;
- `EquationSystem.notifyEquationTermConstantsChange()`.

### Extension points
The method signatures of `AcSolver`, `AcSolverFactory`, `StateVectorScaling`, `OuterLoop`, `AcOuterLoop`, `DcOuterLoop`, `AcOuterLoopConfig`, `DcOuterLoopConfig` and `LfNetworkLoaderPostProcessor` are unchanged. Only the packages of the types they use change ([section 2](#2-java-packages)), and `LfNetworkLoaderPostProcessor` itself is now `com.powsybl.na.network.LfNetworkLoaderPostProcessor`.

Implementations registered with `@AutoService` or in `META-INF/services` only need their imports updated. **The service interface name of `LfNetworkLoaderPostProcessor` changes**, so if you register it by hand, rename the file to `META-INF/services/com.powsybl.na.network.LfNetworkLoaderPostProcessor`.

---

## 6. Reports

### Resource bundles
In 2.4.0, all Open LoadFlow report messages were in one bundle, `com.powsybl.openloadflow.reports`. In 3.0.0 they are split in two:

| Bundle class                                                          | Base name                             | Content                                               |
| --------------------------------------------------------------------- | ------------------------------------- | ----------------------------------------------------- |
| `com.powsybl.na.network.NetworkReportResourceBundle`                  | `com.powsybl.na.network.reports`      | Network loading and validation messages               |
| `com.powsybl.openloadflow.lf.PowsyblOpenLoadFlowReportResourceBundle` | `com.powsybl.openloadflow.lf.reports` | Load flow, security and sensitivity analysis messages |

Both are registered with `@AutoService(ReportResourceBundle.class)`, so code that builds report nodes with the default bundles needs no change.

If you list bundles explicitly, for example in tests, use both:

```java
ReportNode reportNode = ReportNode.newRootReportNode()
        .withResourceBundles(PowsyblOpenLoadFlowReportResourceBundle.BASE_NAME,
                             NetworkReportResourceBundle.BASE_NAME,
                             PowsyblTestReportResourceBundle.TEST_BASE_NAME)
        .withMessageTemplate("test")
        .build();
```

### Renamed message keys
These keys now start with a lowercase letter. Update tests or tools that match on report keys:

| 2.4.0                        | 3.0.0                        |
| ---------------------------- | ---------------------------- |
| `olf.LfActionUtils`          | `olf.lfActionUtils`          |
| `olf.NRMismatch`             | `olf.nrMismatch`             |
| `olf.NRMismatchBusInfo`      | `olf.nrMismatchBusInfo`      |
| `olf.NRMismatchBusInjection` | `olf.nrMismatchBusInjection` |
| `olf.NRMismatchBusV`         | `olf.nrMismatchBusV`         |
| `olf.OuterLoop`              | `olf.outerLoop`              |
| `olf.OuterLoopIteration`     | `olf.outerLoopIteration`     |
| `olf.PqToPvBuses`            | `olf.pqToPvBuses`            |
| `olf.PvToPqMaxRealisticV`    | `olf.pvToPqMaxRealisticV`    |
| `olf.PvToPqMinQ`             | `olf.pvToPqMinQ`             |
| `olf.PvToPqMinRealisticV`    | `olf.pvToPqMinRealisticV`    |

### Severity
The HVDC AC emulation freezing and unfreezing messages, reported at each contingency, are now at `DEBUG` severity instead of `INFO`.

---

## 7. Test code

The test utilities and test networks are no longer published as a test-jar of `powsybl-open-loadflow`. They are now main code of the `powsybl-na-test` artifact.

```xml
<!-- 2.4.0 -->
<dependency>
    <groupId>com.powsybl</groupId>
    <artifactId>powsybl-open-loadflow</artifactId>
    <type>test-jar</type>
    <scope>test</scope>
</dependency>

<!-- 3.0.0 -->
<dependency>
    <groupId>com.powsybl</groupId>
    <artifactId>powsybl-na-test</artifactId>
    <scope>test</scope>
</dependency>
```

Then update the imports: `com.powsybl.openloadflow.test..` becomes `com.powsybl.na.test..`, e.g. `com.powsybl.na.test.LoadFlowAssert` and `com.powsybl.na.test.networks.FourBusNetworkFactory`.

---

## 8. Behavior changes

These changes may change results compared with 2.4.0.

- **Dynamic connectivity:** the default algorithm used by the load flow, security analysis and sensitivity analysis providers is now `DTreeGraphConnectivity` (#1522). Results should be the same; performance changes. To keep the previous algorithm, pass a connectivity factory to the provider constructors.
- **Zero impedance branches:**
  - Flows are restored on Newton-Raphson warm start (#1582).
  - The spanning tree used to compute flows in zero impedance loops prefers branches with lower loading limits (#1544). Flows on parallel zero impedance branches can be distributed differently.
  - Security analysis detects limit violations on zero impedance branches (#1566), so new violations can appear.
- **Limit scaling:** limit reductions are also applied to the legs of three-winding transformers, to tie lines and to boundary lines (#1572).
- **AC/DC converters:**
  - Their active power limits are enforced by a new `AcDcConverterPowerLimits` outer loop when `useActiveLimits` is true (#1542).
  - DC switch resistance is taken into account (#1423).
- **New features:**
  - tan φ regulation: the `REACTIVE_POWER_PER_ACTIVE_POWER` regulation mode of powsybl-core 7.5.0 is supported (#1535).
  - HVDC AC emulation in DC sensitivity analysis (#1424).
  - DC LODF matrix computation (#1538).
- **Fixes:**
  - HVDC set point with several operator strategies (#1532).
  - HVDC actions on a disabled HVDC are ignored (#1533).
  - Reactive capability curve of VSC stations in AC emulation mode (#1531).
  - Generator and load actions in DC sensitivity analysis with distributed slack (#1460).
  - AC sensitivity analysis with operator strategies (#1585).

See the [release notes](https://github.com/powsybl/powsybl-network-analysis/releases) for the complete list of changes.

---

## 9. Links

The project is renamed **PowSyBl Network Analysis**. The old URLs redirect to the new ones.

|                              | 2.4.0                                                   | 3.0.0                                                                 |
| ---------------------------- | ------------------------------------------------------- | --------------------------------------------------------------------- |
| GitHub repository            | `github.com/powsybl/powsybl-open-loadflow`              | `github.com/powsybl/powsybl-network-analysis`                         |
| Documentation                | `powsybl.readthedocs.io/projects/powsybl-open-loadflow` | `powsybl.readthedocs.io/projects/powsybl-network-analysis`            |
| SonarCloud project           | `com.powsybl:powsybl-open-loadflow`                     | `com.powsybl:powsybl-network-analysis`                                |
| Javadoc of the moved classes | `javadoc.io/doc/com.powsybl/powsybl-open-loadflow`      | `javadoc.io/doc/com.powsybl/powsybl-na-*` (e.g. `powsybl-na-network`) |

If you have a local clone, update its remote:

```bash
git remote set-url origin https://github.com/powsybl/powsybl-network-analysis.git
```