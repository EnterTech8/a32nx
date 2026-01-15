# CLAUDE.md - AI Assistant Guide for A32NX Development

This document provides comprehensive guidance for AI assistants working on the FlyByWire A32NX project.

## Project Overview

**Project Name:** FlyByWire A32NX
**Version:** 0.2.0 (Stable)
**Type:** Microsoft Flight Simulator 2020 community mod
**Purpose:** Free, open-source, study-level Airbus A320neo implementation
**Repository:** https://github.com/flybywiresim/a32nx
**License:** Open-source and free

The A32NX project enhances the default MSFS A320neo with realistic systems depth, improved avionics, and authentic aircraft behavior. It's a community-driven effort to bring payware-level quality to a free aircraft.

## Repository Structure

```
/home/user/a32nx/
├── A32NX/                          # Main mod package (ships to users)
│   ├── html_ui/                    # Web-based cockpit instruments
│   │   └── Pages/
│   │       ├── A32NX_Core/         # Aircraft-wide logic (APU, systems)
│   │       └── VCockpit/
│   │           └── Instruments/
│   │               └── Airliners/A320_Neo/
│   │                   ├── PFD/    # Primary Flight Display
│   │                   ├── MFD/    # Multifunction Display
│   │                   ├── EICAS/  # ECAM pages (multiple)
│   │                   ├── CDU/    # Control Display Unit (MCDU)
│   │                   ├── FCU/    # Flight Control Unit
│   │                   ├── Clock/
│   │                   ├── BAT/
│   │                   ├── BRK/
│   │                   └── FDW/
│   ├── SimObjects/                 # Aircraft definitions
│   │   └── AirPlanes/A320_NEO/
│   │       ├── panel/              # Panel.xml (cockpit layout)
│   │       ├── model/              # 3D models
│   │       └── texture/            # DDS textures
│   ├── ModelBehaviorDefs/          # XML behavior definitions
│   │   ├── A32NX_ELEC/             # Electrical system
│   │   ├── A32NX_LIGHTING/         # Lighting system
│   │   └── ...
│   ├── effects/                    # Lighting effects
│   ├── manifest.json               # Package metadata (auto-generated)
│   ├── layout.json                 # File manifest (auto-generated)
│   └── build.py                    # Build script
│
├── src/                            # Source assets
│   ├── sound/                      # Wwise audio project
│   ├── svg/                        # SVG graphics sources
│   └── Textures/                   # Texture sources
│
├── docs/                           # Developer documentation
│   ├── resources.md                # Development tools and setup
│   ├── Classes.md                  # Class hierarchy
│   ├── a320-simvars.md             # Custom SimVars
│   └── i-vars.md                   # Interaction variables
│
├── types/                          # TypeScript definitions
├── .github/                        # GitHub configuration
│   ├── workflows/                  # CI/CD pipelines
│   │   └── ci.yml                  # Auto-generates layout.json
│   ├── Contributing.md             # Contribution guidelines
│   └── ISSUE_TEMPLATE/
│
└── .vscode/                        # VSCode workspace settings
    └── tasks.json                  # Build task configuration
```

## Key Technologies and Frameworks

### Core Technologies
- **JavaScript ES6+**: Primary implementation language (~24,832 lines)
- **HTML5**: UI templating for glass cockpit instruments
- **CSS3**: Styling for displays
- **XML**: Aircraft behavior definitions, systems, panel configuration
- **Python 3**: Build system automation

### Frameworks and APIs
- **Coherent GT**: MSFS HTML UI rendering engine (embedded browser)
- **Microsoft Flight Simulator SDK**: Core simulation APIs
  - `SimVar`: Get/Set simulation variables
  - `Simplane`: Aircraft system queries
  - `registerInstrument()`: Custom element registration
- **Wwise**: Audio middleware (proprietary)
- **Asobo NavSystem Framework**: Navigation and instrument base classes

### Key Classes and Inheritance

```
HTMLElement (Browser API)
  └── UIElement (Asobo)
       └── TemplateElement (Asobo)
            └── BaseInstrument (Asobo)
                 └── NavSystem (Asobo)
                      └── BaseAirliners (Asobo)
                           └── A320_Neo_* (Custom instruments)
                                ├── A320_Neo_PFD
                                ├── A320_Neo_MFD
                                ├── A320_Neo_EICAS
                                ├── A320_Neo_CDU
                                └── ...
```

## Development Environment Setup

### Prerequisites
- Microsoft Flight Simulator 2020 (v1.7.12+)
- Python 3.x
- Text editor (VSCode recommended with provided configuration)
- Git

### Recommended Development Tools
1. **WebUI-DevKit**: In-game overlay for hot-reload, console output
   - https://github.com/dga711/msfs-webui-devkit
   - Essential for rapid development of HTML/JS instruments

2. **Chrome DevTools Backend**: Remote debugging (experimental)
   - https://github.com/dga711/devtools-backend-refurb
   - Note: Finnicky, use with caution

### Setup Steps

1. **Clone the repository**:
   ```bash
   git clone https://github.com/flybywiresim/a32nx.git
   cd a32nx
   ```

2. **Create symlink to Community folder** (recommended):
   ```cmd
   # Windows Command Prompt (run as Administrator)
   mklink /J "C:\Users\<user>\AppData\Roaming\Microsoft Flight Simulator\Packages\Community\A32NX" "C:\path\to\a32nx\A32NX"
   ```
   This allows real-time testing without copying files.

3. **Open in VSCode**: The workspace is pre-configured with build tasks.

4. **Test in simulator**: Launch MSFS and select the Airbus A320neo.

## Architecture and Design Patterns

### Instrument Architecture

Each cockpit instrument follows this pattern:

```javascript
class A320_Neo_InstrumentName extends BaseAirliners {
    constructor() {
        super();
        // Initialize state variables
    }

    get templateID() {
        return "A320_Neo_InstrumentName";
    }

    connectedCallback() {
        super.connectedCallback();
        // Initialize DOM elements
    }

    Update() {
        super.Update();
        if (this.CanUpdate()) {
            // Read SimVars
            // Update display
            // Handle state changes
        }
    }
}

registerInstrument("a320-neo-instrument-element", A320_Neo_InstrumentName);
```

### Key Patterns

1. **SimVar State Management**
   - SimVars are the primary state store
   - Use `L:` prefix for custom local variables
   - Cache previous values to detect changes and minimize updates

2. **Update Loop Pattern**
   - Class-based instruments with `Update()` method called each frame
   - Delta-time based calculations for smooth animations
   - Budget limiting to prevent performance issues
   - Example: PFD has `maxUpdateBudget = 12ms`

3. **Power-Up Self-Test**
   - Displays show self-test sequence when powered on
   - Can take up to 40 seconds (realistic behavior)
   - Check power state before displaying information

4. **Template System (XML)**
   - XML templates with parameter substitution (`#PARAMETER#`)
   - Conditional includes and switch-case logic
   - Heavy reuse of button, switch, and gauge templates

5. **Custom Web Components**
   - Custom HTML elements (e.g., `<a320-neo-pfd-element>`)
   - Encapsulation via Shadow DOM
   - CSS custom properties for theming

### SimVar Usage Examples

```javascript
// Reading standard SimVars
const altitude = SimVar.GetSimVarValue("PLANE ALTITUDE", "feet");
const speed = SimVar.GetSimVarValue("AIRSPEED INDICATED", "knots");
const isOnGround = Simplane.GetIsGrounded();

// Reading custom A32NX variables
const pfdAligned = SimVar.GetSimVarValue("L:A32NX_ADIRS_PFD_ALIGNED", "bool");
const apuFlapOpen = SimVar.GetSimVarValue("L:APU_FLAP_OPEN", "Percent");

// Writing SimVars
SimVar.SetSimVarValue("L:A32NX_NO_SMOKING_MEMO", "bool", 1);
SimVar.SetSimVarValue("L:APU_FLAP_OPEN", "Percent", 100);

// Time-based variables
const absTime = SimVar.GetGlobalVarValue("ABSOLUTE TIME", "Seconds");
const zuluTime = SimVar.GetGlobalVarValue("ZULU TIME", "seconds");
```

### Common Custom SimVars

See `/docs/a320-simvars.md` for complete list. Key examples:
- `L:A32NX_NO_SMOKING_MEMO` - No smoking sign state
- `L:A32NX_ADIRS_PFD_ALIGNED` - ADIRS alignment complete
- `L:A32NX_Neo_ADIRS_START_TIME` - ADIRS alignment start time
- `L:APU_FLAP_OPEN` - APU air intake flap position
- `L:PUSH_CHRONO_CHR` - Chronometer start/stop
- `L:PUSH_CHRONO_RST` - Chronometer reset

## Code Style and Conventions

### EditorConfig Settings (.editorconfig)
- **Charset**: UTF-8
- **Line Endings**: CRLF (Windows-style)
- **Indentation**: 4 spaces (not tabs)
- **Max Line Length**: 180 characters
- **Final Newline**: Do not insert

### JavaScript Conventions

1. **Class Names**: PascalCase with prefix
   ```javascript
   class A320_Neo_PFD extends BaseAirliners { }
   ```

2. **Variable Names**: camelCase
   ```javascript
   this.chronoStart = 0;
   this.lastDisplayTime = null;
   ```

3. **SimVar Caching**: Always cache previous values to detect changes
   ```javascript
   const currentValue = SimVar.GetSimVarValue("L:SOME_VAR", "Bool");
   if (currentValue !== this.lastValue) {
       this.lastValue = currentValue;
       // Update display only when changed
   }
   ```

4. **Update Efficiency**: Minimize DOM updates
   ```javascript
   if (currentDisplayTime !== this.lastDisplayTime) {
       this.lastDisplayTime = currentDisplayTime;
       this.displayElem.textContent = currentDisplayTime;
   }
   ```

5. **Comments**: Use clear, concise comments
   ```javascript
   // Accumulated time since chrono was first started
   this.chronoAcc = 0;
   ```

### XML Conventions

- Use template inheritance for reusable components
- Parameter names in UPPERCASE: `#PARAMETER#`
- Clear, descriptive template names
- Comment complex logic

## Development Workflow

### Git Workflow

1. **Fork the repository** to your personal GitHub account
2. **Create a feature branch** with a clear, descriptive name
   ```bash
   git checkout -b feature/add-fuel-system-improvements
   ```
3. **Make your changes** in the appropriate directories
4. **Run build script** if adding/removing files:
   ```bash
   python A32NX/build.py
   ```
5. **Test thoroughly** in the simulator
6. **Commit with clear messages**:
   ```bash
   git commit -m "Add fuel pump logic to ECAM FUEL page"
   ```
7. **Push to your fork**:
   ```bash
   git push origin feature/add-fuel-system-improvements
   ```
8. **Create Pull Request** to `master` branch

### Branch Strategy
- **master**: Stable releases
- **dev-0.1.1**: Active development (historical, may change)
- **feature branches**: Individual features/fixes

### Commit Message Guidelines
- Clear, descriptive messages
- Focus on WHAT changed and WHY
- Present tense: "Add feature" not "Added feature"
- Examples:
  - ✅ "Fix APU start logic to account for ambient temperature"
  - ✅ "Add ADIRS alignment time calculation based on latitude"
  - ❌ "Fixed stuff"
  - ❌ "Update files"

### Pull Request Guidelines

1. **Keep PRs small and focused**: One issue per PR
2. **Link to related issue**: Reference issue number in PR description
3. **Provide documentation**: Screenshots, references to real A320 documentation
4. **Test thoroughly**: Ensure no regressions
5. **Avoid large PRs**: Difficult to review, higher chance of rejection
6. **Follow PR template**: Fill out all sections

### Testing Strategy

Currently, testing is primarily **manual in-simulator**:
- No formal unit testing framework (Jest, Mocha, etc.)
- Test changes in cold-and-dark, in-flight, and various scenarios
- Verify no conflicts with existing systems
- Check performance impact

**To test your changes**:
1. Launch MSFS with symlinked A32NX folder
2. Load the A320neo in various scenarios
3. Test the specific feature/fix
4. Verify related systems still work
5. Check console for errors (use WebUI-DevKit)

## Building and CI/CD

### Build Script

**Location**: `/A32NX/build.py`

**Purpose**:
- Walks through `effects`, `html_ui`, `SimObjects`, `ModelBehaviorDefs`
- Generates `layout.json` with file hashes, sizes, timestamps
- Updates `manifest.json` with total package size

**Usage**:
```bash
# Manual build
python A32NX/build.py

# Or use VSCode build task
# Press Ctrl+Shift+B
```

### CI/CD Pipeline

**GitHub Actions** (`.github/workflows/ci.yml`):
- Triggers on push to `master` and `dev-0.1.1`
- Steps:
  1. Checkout code
  2. Setup Python 3
  3. Run `build.py`
  4. Auto-commit `layout.json` if changed

### CRITICAL: Don't Commit Build Artifacts

⚠️ **DO NOT manually edit or commit**:
- `layout.json` - Auto-generated by build script
- `manifest.json` - Auto-generated by build script

The CI pipeline handles these automatically. Manual commits cause merge conflicts.

**Exception**: You MUST run `build.py` locally before committing if you:
- Add new files
- Remove files
- Rename files

But don't commit the generated files if you're working on a fork with CI enabled.

## Important Files and Directories

### Must-Read Files

1. **README.md**: Project overview, installation, FAQ
2. **.github/Contributing.md**: Contribution workflow, expectations
3. **docs/Classes.md**: Class hierarchy and architecture
4. **docs/a320-simvars.md**: Custom SimVar documentation
5. **docs/resources.md**: Development tools and tips
6. **A32NX/manifest.json**: Package dependencies and metadata

### Critical Directories

1. **A32NX/html_ui/Pages/VCockpit/Instruments/Airliners/A320_Neo/**
   - All custom instruments (PFD, MFD, ECAM, etc.)
   - Each subdirectory is a separate instrument
   - Contains HTML, CSS, and JS files

2. **A32NX/html_ui/Pages/A32NX_Core/**
   - Aircraft-wide logic not tied to specific displays
   - APU system implementation
   - Under active development/reorganization

3. **A32NX/ModelBehaviorDefs/**
   - XML system definitions
   - Electrical, lighting, brake systems
   - Template-based component definitions

4. **A32NX/SimObjects/AirPlanes/A320_NEO/panel/**
   - `panel.xml`: Defines all cockpit instruments, electrical circuits
   - Critical for instrument registration

### File Naming Conventions

- **Instruments**: `A320_Neo_[InstrumentName].js`
- **Templates**: `A320_Neo_[InstrumentName].html`
- **Styles**: `A320_Neo_[InstrumentName].css`
- **Custom elements**: `<a320-neo-[instrument]-element>`

## Common Development Tasks

### Adding a New Instrument

1. Create directory in `/A32NX/html_ui/Pages/VCockpit/Instruments/Airliners/A320_Neo/`
2. Create files:
   - `A320_Neo_NewInstrument.html` (template)
   - `A320_Neo_NewInstrument.js` (logic)
   - `A320_Neo_NewInstrument.css` (styles)
3. Register instrument in JS file:
   ```javascript
   registerInstrument("a320-neo-newinstrument-element", A320_Neo_NewInstrument);
   ```
4. Add to `panel.xml` in SimObjects
5. Run `build.py`
6. Test in simulator

### Modifying Existing Instrument

1. Locate instrument in `/A32NX/html_ui/.../A320_Neo/[Instrument]/`
2. Read existing code to understand current implementation
3. Make changes to JS, HTML, or CSS files
4. Test with WebUI-DevKit for hot reload
5. Verify in simulator
6. Commit changes (no need to run `build.py` if no files added/removed)

### Adding Custom SimVar

1. Choose descriptive name with `L:A32NX_` prefix
2. Document in `/docs/a320-simvars.md`
3. Use in code:
   ```javascript
   SimVar.SetSimVarValue("L:A32NX_MY_NEW_VAR", "Bool", 1);
   ```
4. Consider impact on other systems

### Modifying XML Systems

1. Locate XML file in `/A32NX/ModelBehaviorDefs/`
2. Understand template structure
3. Make changes following XML syntax
4. Test in simulator (XML changes require sim restart)
5. Document changes if adding new templates

### Adding ECAM Page

ECAM pages are complex. See existing implementations in:
- `/A32NX/html_ui/.../EICAS/Pages/`

Example pages:
- `A320_Neo_EICAS_APU.js` - APU page
- `A320_Neo_EICAS_DOOR.js` - Door page
- `A320_Neo_EICAS_BLEED.js` - Bleed page

Follow existing pattern for consistency.

## Things to Avoid

### Code Quality

❌ **Don't add features without documentation**
- Always provide real A320 documentation/references
- No "cool ideas" that aren't realistic

❌ **Don't add features from other aircraft variants**
- This is specifically an A320neo, not A319/A321/A320ceo

❌ **Don't break existing functionality**
- Test thoroughly before committing
- Check for regressions

❌ **Don't optimize prematurely**
- Keep code readable first
- Profile before optimizing

### Git and CI/CD

❌ **Don't manually edit `layout.json` or `manifest.json`**
- CI handles these automatically
- Manual edits cause merge conflicts

❌ **Don't enable GitHub Actions on your fork**
- Can cause issues with auto-commits
- Let upstream CI handle builds

❌ **Don't commit large PRs**
- Keep changes focused and reviewable
- One feature/fix per PR

❌ **Don't push directly to master**
- Always use feature branches
- Always submit PRs for review

### Development Practices

❌ **Don't use modern JS features not supported by Coherent GT**
- Coherent GT uses older Chromium version
- Test carefully or stick to ES6

❌ **Don't hardcode values that should be SimVars**
- Use SimVars for all simulation state
- Keep code data-driven

❌ **Don't forget to check power state**
- Instruments shouldn't work on battery alone
- Most systems require external power, APU, or engine generators

❌ **Don't block the main thread**
- Keep `Update()` methods fast
- Use update budgets and throttling

## Realistic Implementation Guidelines

This is a **study-level aircraft** aiming for maximum realism.

### Always Provide References

When implementing features, reference real A320 documentation:
- FCOM (Flight Crew Operating Manual)
- FCTM (Flight Crew Training Manual)
- AMM (Aircraft Maintenance Manual)
- System schematics and diagrams

Include references in PR descriptions and code comments.

### Common A320 Systems

Familiarize yourself with these systems:
- **ADIRS**: Air Data Inertial Reference System (alignment time, accuracy)
- **ECAM**: Electronic Centralized Aircraft Monitoring
- **FMA**: Flight Mode Annunciator (complex logic)
- **ELAC/SEC/FAC**: Flight control computers
- **Electrical**: Batteries, APU gen, engine gens, external power
- **Hydraulic**: Blue, Green, Yellow systems
- **Pneumatic**: APU bleed, engine bleed, packs
- **Fuel**: Tanks, pumps, crossfeed

### Timing and Behavior

Implement realistic timing:
- APU startup: ~30-60 seconds
- ADIRS alignment: 7-10 minutes (latitude dependent)
- Display self-test: Up to 40 seconds
- System response times should feel authentic

## Resources and Documentation

### Internal Documentation
- `/docs/resources.md` - Development tools
- `/docs/Classes.md` - Architecture
- `/docs/a320-simvars.md` - Custom variables
- `/docs/i-vars.md` - Interaction variables
- `/README.md` - Project overview

### External Resources
- [FlyByWire Discord](https://discord.gg/UjzuHMU) - Community support, #dev-support channel
- [Trello Board](https://trello.com/b/z3jimJLq/study-level-a320neo) - Development roadmap
- [P3D XML Gauge Reference](http://www.prepar3d.com/SDK/SimObject%20Creation%20Kit/Panels%20and%20Gauges%20SDK/creating%20xml%20gauges.html) - Still applicable to MSFS
- [WebUI-DevKit](https://github.com/dga711/msfs-webui-devkit) - Essential development tool

### MSFS SDK
- SimConnect documentation
- SimVar reference
- Coherent GT documentation (limited)

## Issue Tracking and Support

### Reporting Bugs
1. Check if issue already exists on GitHub
2. Use issue templates provided
3. Include:
   - Clear description
   - Steps to reproduce
   - Screenshots if applicable
   - MSFS version
   - A32NX version

### Feature Requests
1. Check Trello board for planned features
2. Open GitHub issue with feature request template
3. Provide real-world documentation/references
4. Explain use case and benefit

### Getting Help
- **Dev Support**: Discord #dev-support channel
- **User Support**: Discord support channels (not GitHub issues)
- **Documentation**: Check `/docs/` directory first

## Version and Dependencies

### Current Version
- **A32NX**: 0.2.0 (Stable)
- **MSFS Minimum**: 1.7.12

### Dependencies (from manifest.json)
- `asobo-aircraft-a320-neo`: 0.1.51
- `asobo-vcockpits-instruments-a320-neo`: 0.1.38
- `asobo-vcockpits-instruments-airliners`: 0.1.13
- `fs-base-aircraft-common`: 0.1.61

These are base MSFS packages. A32NX overrides and extends them.

### Package Type
- **Content Type**: AIRCRAFT
- **Manufacturer**: Airbus
- **Creator**: Iceman (original), FlyByWire community

## Quick Reference Commands

```bash
# Build the project
python A32NX/build.py

# Or in VSCode
Ctrl+Shift+B

# Create symlink (Windows, run as Admin)
mklink /J "C:\Users\<user>\AppData\Roaming\Microsoft Flight Simulator\Packages\Community\A32NX" "C:\path\to\a32nx\A32NX"

# Git workflow
git checkout -b feature/my-feature
# Make changes
python A32NX/build.py  # If files added/removed
git add .
git commit -m "Clear description of changes"
git push origin feature/my-feature
# Create PR on GitHub
```

## Code Owner

- `/A32NX/html_ui/Pages/A32NX_Core/`: AdenFlorian

See `CODEOWNERS` file for details.

---

## Summary for AI Assistants

When working on this project:

1. **Read before modifying**: Always read existing code before suggesting changes
2. **Follow conventions**: Match existing code style, patterns, naming
3. **Test thoroughly**: Manual in-simulator testing is required
4. **Keep PRs focused**: One feature/fix per PR, small and reviewable
5. **Document with references**: Use real A320 documentation
6. **Respect the build system**: Run `build.py` when needed, don't commit artifacts
7. **Use SimVars correctly**: Cache values, minimize updates, check power state
8. **Be realistic**: This is a study-level aircraft, accuracy matters
9. **Check resources**: Read `/docs/` before asking questions
10. **Community-driven**: Respectful collaboration, help others

This is a passion project by aviation enthusiasts. Quality, realism, and community collaboration are paramount.

---

**Last Updated**: 2026-01-15
**Document Version**: 1.0
**For**: A32NX v0.2.0 (Stable)
