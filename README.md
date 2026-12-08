# Vehicle Application Coverage Tool

A Windows desktop application that helps catalog teams identify where parts already listed for one vehicle may be missing from a related vehicle’s catalog coverage. It validates vehicle identities, compares existing applications, and produces reports supporting review and preparation of import files.

Built with **C#/.NET, Python, and SQL Server**. The application is named **SisterTwin** in the source code and recorded interface.

## The business problem

An automotive parts catalog records more than products. It describes which vehicles each part applies to, including conditions such as model year, engine, installation position, and region. Each record is an **application**, and one part can have many applications.

Related vehicles provide a starting point for finding missing coverage. A part may already be cataloged for one vehicle while a related vehicle has no corresponding application. However, a vehicle relationship alone does not establish that the part fits.

For catalog and product teams, investigating these gaps requires bringing together several sources: a relationship list, existing part applications, vehicle identities, and detailed vehicle attributes. The challenge is to identify useful candidates while preserving the conditions and exceptions that need human review.

## What I built

SisterTwin brings those comparisons into a desktop reporting workflow. Users can preview a vehicle-pair list, submit an analysis, follow its progress, and open the resulting reports without operating the SQL scripts themselves.

The application checks vehicle identities against **VCdb, the Vehicle Configuration Database**, then compares catalog coverage in both directions. It evaluates potential reference applications and labels the results as **Include**, **Exclude**, or **Needs review**, with reasons.

For example, the recorded report shows Honda Civic applications evaluated as candidates for missing Acura EL coverage for 1997. The report retains the source part, reference and target vehicles, year, and selection decision. A selected candidate still requires review before becoming an approved catalog application.

### See the application in use

![SisterTwin submitting a real report request, displaying progress, and opening the resulting validation and coverage reports](https://raw.githubusercontent.com/Kuvelet/SisterTwin-Vehicles/main/assets/sistertwin-live.gif)

*Recorded from the deployed application on November 17, 2026. The walkthrough uses a real report run and actual results. Waiting time is shortened, and worksheet views are cropped for readability. No processing is simulated.*

[Watch the video](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/assets/sistertwin-live.mp4) · [View a still image](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/assets/sistertwin-live.png)

## How it works

1. **Read the vehicle relationships.** A CSV supplies two make/model combinations and a year or inclusive year range. The application validates the input and expands each range into individual years.
2. **Validate both vehicles.** The workflow checks each make/model/year against VCdb. Invalid entries remain visible in the validation report.
3. **Identify coverage gaps.** For valid pairs, SQL compares product descriptions in both directions to find descriptions present on one vehicle but absent from the other.
4. **Evaluate candidate applications.** Existing application details are matched against the target vehicle’s engine and region information in the **PIM, or product information management, vehicle dictionary**.
5. **Select a reference or flag uncertainty.** The analysis compares eligible part sets across reference vehicles. It selects a reference only when that reference contains the complete eligible set; unresolved cases remain marked for review.
6. **Publish the reports.** The application verifies and publishes both workbooks together, then displays completion and provides access to the report folder.

| Output | How it is used |
| --- | --- |
| Vehicle-validation report | Identifies valid and invalid vehicle combinations for each year |
| Coverage-gap report | Preserves part and application details, target vehicles, selection decisions, and review reasons |
| Import files prepared afterward | Convert reviewed candidates into the receiving catalog system’s required format |

**The application generates the reports. Final import-file preparation, catalog-system validation, overlap review, and import are subsequent manual steps.**

## Technologies and system design

```mermaid
flowchart LR
    A["C# desktop client"] -->|"Vehicle list and request"| B["Shared file queue"]
    B --> C["Python worker and workflow"]
    C <--> D["SQL Server: catalog, VCdb and PIM data"]
    C --> E["Validation and coverage reports"]
    C -->|"Status and logs"| A
    E --> F["Human review and import-file preparation"]
    F --> G["Catalog validation and import"]
```

| Technology or component | Role |
| --- | --- |
| C# / .NET 8 Windows Forms | Vehicle-list preview, CSV validation, request submission, worker status, and live logs |
| Python | Serial job processing, workflow coordination, input snapshots, validation checks, and failure reporting |
| SQL Server | Year expansion, catalog comparisons, target eligibility matching, and reference selection |
| `pyodbc` | Database connections and execution using Windows authentication |
| `openpyxl` | Report generation, preservation of text values, and workbook checks |
| Shared Windows folders | Request queue, run records, status, logs, and published reports |

The desktop client submits work to a designated Windows worker instead of running the database workflow inside the interface. This keeps processing separate from the user’s window: closing the client does not cancel an active job.

### Design choices and reliability

**Keep ambiguous results visible.** The current SQL algorithm checks part-set completeness before applying tie-breaking rules. It does not silently combine incomplete reference vehicles into a proposed application set. Selected references retain their detailed application rows.

**Prevent overlapping workflow runs.** The worker processes requests serially, while a SQL application lock protects the coordinated workflow from competing executions.

**Check data at each boundary.** The implementation records an input snapshot and checksum, verifies expansion and transfer results, checks expected report columns, and reconciles decision counts during export.

**Publish a complete report pair.** Both workbooks are prepared in a staging folder and checked before the folder is renamed into the published report location.

Transactions apply to individual stages. A later failure can leave earlier database stages committed, so the application records the failure and does not automatically rerun the job. Further implementation details are in the [technical design](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/docs/technical-design.md).

## My contribution

I built SisterTwin from scratch after listening to the catalog team’s needs. My implementation work connected the business rules to a usable workflow:

- SQL transformations and selection logic for identifying gaps and evaluating reference applications.
- Python coordination for validation, database transfers, report generation, and failure handling.
- A C# desktop interface for input review, job submission, progress, and report access.

The company catalog, PIM system, and VCdb were existing external data sources. The application uses their records and structures; it does not replace those systems or establish physical part compatibility independently.

## Results and practical value

The reports give reviewers a consistent place to inspect potential additions, their reference applications, and the reasons for selection or exclusion. They support preparation of import files while keeping unresolved cases visible.

The initial phase resulted in **62k additional application lines imported after cleanup and validation**. This is my reported project outcome. It counts imported application records, not unique parts or vehicles, and is separate from the current algorithm’s candidate totals.

The November 2026 recording demonstrates the implemented reporting workflow:

| Recorded result | Count |
| --- | ---: |
| Input vehicle pairs | 96 |
| Expanded pair-years | 899 |
| Gap-analysis report rows | 45,940 |

These report rows include selected, excluded, and review-required results. They are not a count of new catalog imports. No time-saving or productivity improvement has been measured in the repository’s verification evidence.

## Current status and limitations

The recorded version is a working Windows desktop application with a background worker, SQL analysis, and report generation. The public repository preserves its sanitized implementation.

Important boundaries:

- VCdb validation confirms make/model/year identities, not physical part fitment.
- Gap detection operates at the product-description level. It does not find every missing individual part within a description the target vehicle already has.
- Results depend on the accuracy of the relationship list, catalog records, and vehicle dictionary.
- Final import-file generation and catalog import are not automated.
- The worker depends on a configured Windows host being signed in, awake, and connected. It is not a Windows service.

The recorded verification includes a successful Windows client build and **30 passing offline tests** covering input validation, mocked transaction and rollback behavior, workflow locks, report output, and publication failures. Database calls are blocked or mocked in those tests; they do not execute the SQL procedure bodies.

The real report run demonstrates end-to-end operation in the existing environment. It does not establish clean-machine recovery, physical-fit accuracy, or correctness across every possible dataset. See [verification and limitations](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/docs/verification.md).

A possible future improvement is an approval-to-import audit trail connecting each candidate to a reviewer decision, validation outcome, and imported record. That capability is not implemented.

## Technical review and setup

### Where to start

| Review area | Source |
| --- | --- |
| Desktop submission and status handling | [`Program.cs`](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/src/AppSource/Program.cs) |
| Queue processing and worker lifecycle | [`sistertwin_worker.py`](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/src/Worker/sistertwin_worker.py) |
| Seven-stage workflow and report publication | [`run_sistertwin_workflow.py`](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/src/Workflow/run_sistertwin_workflow.py) |
| Coverage and reference-selection rules | [v7 SQL procedure](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/sql/dbo.usp_CreateSisterTwin_DescriptionGapReport_v7.sql) |
| External schemas and component references | [Source map and data contracts](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/docs/source-map.md) |

### Public repository versus deployed application

Operational paths, server and database identifiers, a company-specific schema name, branding assets, and private configuration have been removed or replaced in the source package. Production datasets, downloadable report workbooks, binaries, and private history are excluded.

The separately authorized recording shows the deployed interface and visible report data. The repository contains no substitute catalog or sample database, so full execution requires compatible external sources and permissions. See the [sanitization record](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/docs/sanitization.md).

### Build and offline tests

From the repository root, with Windows and a .NET SDK capable of targeting .NET 8 Windows Forms:

```powershell
.\src\Build_App.ps1
```

For the Python checks:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r src/Workflow/requirements.txt
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

The tests use temporary configuration and do not require company databases. The captured environment used Python 3.14; the requirements file contains dependency ranges rather than a fully locked environment.

### Configure full execution

Full operation additionally requires the .NET 8 Windows Desktop Runtime, Microsoft ODBC Driver 18 for SQL Server, compatible catalog/PIM/VCdb sources, Windows-account database access, and a shared folder.

Copy `src/Config/settings.example.json` to `settings.json`, configure the worker and share, and review the placeholder endpoints in the C#, Python, and SQL files. Changing the JSON file alone does not update the client’s compiled paths or all database references.

Follow the [build, configuration, and recovery guide](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/docs/reconstruction.md) in a separate test environment before deployment. The workflow rebuilds analysis tables, and `Check_Setup.cmd` contacts the configured databases; it is not an offline test.
