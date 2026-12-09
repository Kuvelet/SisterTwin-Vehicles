# Vehicle Application Coverage Tool

**A Windows desktop application that identifies potential gaps in vehicle application coverage by comparing related vehicles, validating their identities against VCdb, and producing reports for catalog review and import-file preparation.**

A part can already be listed for one vehicle while a related vehicle has no corresponding catalog coverage. Investigating that gap requires more than copying an application: vehicle identities, engines, regions, and existing application conditions must be considered together.

I built this tool to bring that investigation into a repeatable workflow. Catalog teams can submit a vehicle relationship list, follow the analysis, and review candidate applications with the reasons for their selection, exclusion, or referral for further review.

Built with **C#/.NET, Python, and SQL Server**. The application appears as **SisterTwin** in the source code and recorded interface.

## The business problem

An automotive parts catalog connects products to the vehicles they fit. Each **vehicle application** records a part’s applicability to a vehicle, often with conditions such as model year, engine, installation position, and region. One part can have many application records.

Related vehicles provide a useful starting point for investigating missing coverage. However, the relationship itself does not establish that a particular part fits both vehicles.

For catalog and product teams, the work involves connecting a vehicle relationship list with existing applications, standardized vehicle identities, and detailed vehicle attributes. Reviewers need to identify potential additions without losing the conditions and exceptions attached to the original records.

The project turns those comparisons into a consistent analysis and reporting process, with unresolved cases kept visible for human review.

## What the application does

Users can preview the current vehicle list or submit a replacement CSV, generate reports, follow processing through status updates and logs, and open the completed report folder.

The application uses three sources:

| Source | Purpose |
| --- | --- |
| **Vehicle relationship list** | Identifies the vehicle pairs and years to investigate. |
| **VCdb, the Vehicle Configuration Database** | Checks that each make, model, and year combination exists. |
| **Catalog applications and the PIM vehicle dictionary** | Supply existing part applications and target-vehicle attributes. PIM means product information management. |

For each valid pair, the tool compares coverage in both directions and evaluates candidate applications. Results carry **Include**, **Exclude**, or **Needs review** decisions, with explanatory reasons.

In the recorded report, Honda Civic applications are evaluated as candidates for missing Acura EL coverage for 1997. Reviewers can see the source part, reference vehicle, target vehicle, year, application details, and selection decision together.

The tool generates the analysis reports. Reviewers then prepare import files, complete catalog-system validation and overlap checks, and import approved additions.

### See the application in use

![SisterTwin submitting a real report request, displaying progress, and opening the resulting validation and coverage reports](https://raw.githubusercontent.com/Kuvelet/SisterTwin-Vehicles/main/assets/sistertwin-live.gif)

*Recorded from the deployed application on November 17, 2026, using a real report run and actual results. Waiting time is shortened, and worksheet views are cropped for readability. No processing is simulated.*

[Watch the video](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/assets/sistertwin-live.mp4) · [View a still image](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/assets/sistertwin-live.png)

## How the workflow works

1. **Read and validate the input.** A CSV supplies two make/model combinations and a year or inclusive year range. The workflow checks the input and expands ranges into individual years.

2. **Check vehicle identities.** Both vehicles are matched against VCdb for each year. Invalid combinations remain visible in the validation report; only valid pairs proceed to coverage analysis.

3. **Find missing coverage.** SQL compares product descriptions in both directions, identifying descriptions present on one vehicle but absent from the other.

4. **Evaluate target eligibility.** Candidate applications are matched to the target vehicle dictionary using make, model, year, and engine text. Target-region availability determines whether a row can participate in reference selection.

5. **Select a reference or flag the group.** The analysis checks whether one reference vehicle contains the complete eligible part set for the target vehicle, year, and description. If none does, the group remains marked for review. When several qualify, defined tie-breaking rules select one.

6. **Generate and publish the reports.** The workflow checks the output and publishes the validation and coverage workbooks together. The desktop client then displays completion and provides access to the report folder.

| Output | What it gives the reviewer |
| --- | --- |
| **Vehicle-validation report** | Validity results for both vehicles in each pair and year. |
| **Coverage-gap report** | Candidate parts, reference and target vehicles, application conditions, decisions, and review reasons. |

Selected references retain their detailed application rows, including positions, notes, and other qualifiers needed during review.

## Technologies and system design

| Technology or component | Role |
| --- | --- |
| **C# / .NET 8 Windows Forms** | Desktop interface for input preview, submission, processing status, logs, and report access. |
| **Python** | Worker processing, workflow coordination, input snapshots, validation checks, and failure reporting. |
| **SQL Server** | Year expansion, coverage comparisons, eligibility matching, and reference selection. |
| **`pyodbc`** | Database connectivity and SQL execution using Windows authentication. |
| **`openpyxl`** | Workbook generation, text-value preservation, formatting, and output checks. |
| **Shared Windows folders** | Exchange of requests, status, logs, run history, and reports. |

```mermaid
flowchart LR
    Client["Windows desktop client"] -->|Vehicle list and request| Queue["Shared-folder queue"]
    Queue --> Worker["Python worker"]
    Worker --> Workflow["Validation and reporting workflow"]
    Workflow <--> SQL["SQL Server: catalog, VCdb, and PIM data"]
    Workflow --> Reports["Validation and coverage reports"]
    Worker -->|Status and logs| Client
    Reports --> Review["Human review and import-file preparation"]
    Review --> Import["Catalog validation and import"]
```

The desktop client submits work to a designated Windows worker. Processing is separate from the interface, so closing the client does not cancel an active job. This arrangement uses the existing Windows and SQL environment without requiring each user to run Python or operate database scripts.

### Design choices and reliability measures

**Require a complete reference before selection.** The SQL logic checks part-set completeness before applying tie-breaking rules. It flags groups without a complete reference instead of silently combining incomplete references.

**Coordinate shared database work.** The worker processes requests serially, and a SQL application lock protects the workflow from competing executions that use the same lock.

**Check data between stages.** Input snapshots and checksums preserve the submitted list. Expansion counts, transferred records, validation results, and export decision totals are checked as processing proceeds.

**Preserve report values.** The exporter writes identifiers as text, retaining leading zeros and preventing formula-like values from becoming spreadsheet formulas.

**Publish both reports together.** Workbooks are prepared and checked in a staging folder before that folder is renamed into the published report location.

Transactions protect individual stages rather than the entire database-and-file workflow. Failures are recorded, and interrupted jobs are not automatically replayed.

[Read the technical design and selection rules](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/docs/technical-design.md)

## My contribution

I built SisterTwin from scratch after listening to the catalog team’s needs.

I translated those needs into SQL rules for identifying coverage gaps and evaluating reference applications, Python workflows for coordinating processing and generating reports, and a C# desktop interface for submitting work and reviewing progress.

My implementation also included input validation, workflow coordination, output checks, and failure handling so the analysis could operate as a repeatable application workflow.

The company catalog, PIM system, and VCdb were existing data sources. My work connected them and implemented the comparison and reporting logic around their records.

## Results and practical value

The reports give reviewers a consistent place to inspect potential additions, the applications supporting them, and the reasons for inclusion, exclusion, or further review. This supports import-file preparation while preserving the information needed to evaluate each candidate.

**The initial phase supported 62k additional application lines imported after cleanup and validation.** This is my reported project outcome and refers to imported application records, not unique parts or vehicles. The public repository does not contain the historical import ledger.

A separate recorded run demonstrates the current reporting workflow:

| Recorded run | Count |
| --- | ---: |
| Input vehicle pairs | 96 |
| Vehicle-pair and year combinations after expansion | 899 |
| Coverage-gap report rows | 45,940 |

The report rows include selected candidates, exclusions, and cases requiring review. They are analysis output, not additional imports or a reconstruction of the earlier 62k result.

## Current scope

The project is a working Windows desktop application with a background worker, SQL analysis, and report generation. It focuses on missing coverage at the **product-description level** across supplied vehicle relationships.

VCdb checks establish vehicle identity. Candidate evaluation then uses existing catalog applications and target-vehicle attributes to support review. Physical compatibility decisions, final import-file preparation, and catalog import remain part of the downstream catalog process.

The public repository preserves the sanitized desktop client, worker, Python workflow, SQL procedures, and structural data contracts. Full execution requires compatible external databases, permissions, and a configured Windows worker host.

The documented verification includes a successful Windows client build and **30 passing offline tests** covering input validation, workflow coordination, mocked transaction behavior, report generation, and publication failures. The tests block or mock database calls; they exercise application behavior without executing the SQL procedure bodies.

The recorded real report run demonstrates the complete workflow in the existing environment. Detailed verification evidence and reconstruction considerations are documented separately.

[Verification evidence](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/docs/verification.md)

## Technical review and setup

### Where to start in the source

| Review area | Source |
| --- | --- |
| Desktop submission and status handling | [Program.cs](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/src/AppSource/Program.cs) |
| Queue processing and worker lifecycle | [sistertwin_worker.py](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/src/Worker/sistertwin_worker.py) |
| Workflow stages and report publication | [run_sistertwin_workflow.py](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/src/Workflow/run_sistertwin_workflow.py) |
| Coverage and reference-selection logic | [v7 SQL procedure](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/sql/dbo.usp_CreateSisterTwin_DescriptionGapReport_v7.sql) |
| Report generation and value preservation | [export_sistertwin_v7.py](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/src/Workflow/export_sistertwin_v7.py) |
| External source requirements | [Source map and data contracts](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/docs/source-map.md) |

### Public source and operational configuration

The public package contains sanitized implementation code. Operational paths, server and database identifiers, branding assets, and private configuration have been removed or replaced. Production datasets, report workbooks, binaries, and private history are excluded.

The separately authorized recording shows the deployed interface and actual report data. There is no substitute catalog or sample database in the repository.

[Sanitization record](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/docs/sanitization.md)

### Build and run the offline tests

To build the desktop client on Windows, use a .NET SDK capable of targeting .NET 8 Windows Forms:

```powershell
.\src\Build_App.ps1
```

For the Python checks, run from the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r src/Workflow/requirements.txt
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

The offline tests use temporary configuration and do not require company databases. The captured environment used Python 3.14; dependencies are specified as version ranges.

### Configure full execution

Full operation requires the .NET 8 Windows Desktop Runtime, Python dependencies, Microsoft ODBC Driver 18 for SQL Server, compatible catalog/PIM/VCdb sources, Windows-account database access, and a shared folder.

The configuration guide covers the settings file, compiled client paths, database references, worker launchers, permissions, and SQL installation. Updating the settings JSON alone does not configure every component.

Follow the [build, configuration, and recovery guide](https://github.com/Kuvelet/SisterTwin-Vehicles/blob/main/docs/reconstruction.md) in a separate test environment. The workflow rebuilds analysis tables, and the setup checker contacts configured databases.

Built by [Can Kuvelet](https://kuvelet.github.io/portfolio/).
