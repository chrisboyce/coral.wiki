## Repo Initialization
How should we initialize a monorepo? What about adding to an existing monorepo?

### Nx
**Initialization Command:**
`create-nx-workspace`

*Arguments*
- `allPrompts` - prompts which package manager to use
- `appName` - name of application for pregenerated apps
- `ci` - generates ci workflow file based on supplied ci (github, circleci, azure)
- `cli` - choice of cli to use (nx, angular)
- `defaultBase` - base for new projects
- `interactive` 
- `name` - name of repository
- `nxCloud` - use their nx cloud service
- `packageManager` - package manager to use
- `preset` - workspace preset, customizes initial content in your workspace
- `style`
- `version` - version number

**Existing Monorepo Support**

They have a script `add-nx-to-monorepo` to convert existing Lerna, Yarn, PNPM, or NPM monorepo

**Barrier to Getting Started**

Run `create-nx-workspace`, select a preset and select whether or not you want to use nx cloud and the repo is ready

### Bazel
**Initialization Command:**
None

**Existing Monorepo Support**

**Barrier to Getting Started**

### Pants
**Initialization Command:**
None

**Existing Monorepo Support**

**Barrier to Getting Started**

### Plz
**Initialization Command:**
None

**Existing Monorepo Support**

**Barrier to Getting Started**

### Rush
**Initialization Command:**
None

**Existing Monorepo Support**

**Barrier to Getting Started**

### Turborepo
**Initialization Command:**
None

**Existing Monorepo Support**

**Barrier to Getting Started**

### Lerna
**Initialization Command:**
None

**Existing Monorepo Support**

**Barrier to Getting Started**

### Bit
**Initialization Command:**
None

**Existing Monorepo Support**

**Barrier to Getting Started**
