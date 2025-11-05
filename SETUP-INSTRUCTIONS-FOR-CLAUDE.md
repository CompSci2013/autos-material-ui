# Setup Instructions for AUTOS-Material-UI Repository

**Date Created:** 2025-11-05
**Purpose:** Guide Claude through setting up the AUTOS-Material-UI repository (forked from AUTOS main branch)

---

## Context

You are working in the `/home/odin/projects/autos-material-ui/` directory. This repository has been created as a functional equivalent of the original AUTOS web application, with the key difference being that it uses **Angular Material UI** instead of NG-ZORRO for the UI component library.

A similar fork was recently completed for **AUTOS-PrimeNG** (located at `/home/odin/projects/autos-prime-ng/`), which you can reference as an example of the work that needs to be done here.

---

## Key Requirements

### 1. Port Assignment
- **Dev container port:** **4202** (NOT 4201 or 4200)
- Port 4200 is reserved for the original AUTOS dev container
- Port 4201 is reserved for the AUTOS-PrimeNG dev container
- Port 4202 is for THIS repository (AUTOS-Material-UI)

### 2. Naming Conventions
- **Repository name:** `autos-material-ui`
- **Namespace:** `autos-material-ui`
- **Image names:**
  - Frontend: `localhost/autos-material-ui-frontend:dev` and `localhost/autos-material-ui-frontend:prod-v1.0.0`
  - Backend: `localhost/autos-material-ui-backend:v1.4.1`
- **URLs:** `http://autos-material-ui.minilab`
- **Kubernetes services:**
  - `autos-material-ui-backend.autos-material-ui.svc.cluster.local:3000`
  - `autos-material-ui-frontend.autos-material-ui.svc.cluster.local:80`

### 3. UI Library
- Replace all references to NG-ZORRO with **Angular Material UI**
- Update documentation to reflect Material UI components
- Note: This is an enterprise-grade Material Design component library for Angular

### 4. Shared Infrastructure
- **Backend:** Shared with original AUTOS (same code, different image names for isolation)
- **Elasticsearch:** Shared data store at `elasticsearch.data.svc.cluster.local:9200`
- **Index:** `autos-unified` (shared with original AUTOS and AUTOS-PrimeNG)

---

## Tasks to Complete

### Task 1: Update Dockerfile.dev
**File:** `frontend/Dockerfile.dev`

- Change `EXPOSE 4200` to `EXPOSE 4202`
- This ensures the dev container uses port 4202

### Task 2: Update CLAUDE.md
**File:** `CLAUDE.md`

Perform comprehensive updates throughout the entire document:

#### Header Updates
- Application name: `AUTOS` → `AUTOS-Material-UI`
- Path: `/home/odin/projects/autos/` → `/home/odin/projects/autos-material-ui/`
- Purpose: Add "(Material UI implementation)"
- Created date: `2025-11-05`
- Updated date: `2025-11-05`

#### Throughout the Document
- **All paths:** `/home/odin/projects/autos/` → `/home/odin/projects/autos-material-ui/`
- **UI Library:** `NG-ZORRO` → `Angular Material UI` (or just "Material UI")
- **Namespace:** `autos` → `autos-material-ui`
- **Image names:**
  - `autos-frontend` → `autos-material-ui-frontend`
  - `autos-backend` → `autos-material-ui-backend`
- **Dev port:** `4200` → `4202` (and note that 4200 is for original AUTOS, 4201 is for AUTOS-PrimeNG)
- **URLs:** `http://autos.minilab` → `http://autos-material-ui.minilab`
- **Kubernetes resources:** Update all service names, deployment names, namespaces
- **Commands:** Update all `kubectl`, `podman`, and `curl` commands with new names

#### Specific Sections to Update
1. **Infrastructure Overview**
   - AUTOS Project Location → AUTOS-Material-UI Project Location
   - Update Kubernetes Resources section

2. **Application Architecture**
   - Update architecture diagram with new URL and "Angular Material UI Library"
   - Note shared Elasticsearch

3. **Container Images**
   - Frontend dev image: `localhost/autos-material-ui-frontend:dev` on port 4202
   - Frontend prod image: `localhost/autos-material-ui-frontend:prod-v1.0.0`
   - Backend image: `localhost/autos-material-ui-backend:v1.4.1`
   - Update deployment procedures

4. **Technology Stack**
   - Development Port: `4202 (hot reload) - Ports 4200 and 4201 reserved for original AUTOS and AUTOS-PrimeNG`
   - UI Library: `Angular Material UI (Google's Material Design for Angular)`

5. **Development Workflows**
   - Update all bash commands with new paths and ports
   - Dev server access: `http://192.168.0.244:4202` or `http://localhost:4202`

6. **Quick Start Commands**
   - Update all kubectl commands with namespace `autos-material-ui`
   - Update container names and image names

7. **Troubleshooting**
   - Update all commands and examples

8. **Changelog**
   - Add new entry at the top:
     ```
     ### 2025-11-05 (v1.0.0) - AUTOS-Material-UI Initial Fork

     - **Created AUTOS-Material-UI Repository** - New Material UI-based implementation
       - Forked from AUTOS main branch (commit 23ab55a)
       - Replaced NG-ZORRO with Angular Material UI library
       - Updated all paths from `/home/odin/projects/autos/` to `/home/odin/projects/autos-material-ui/`
       - Changed namespace from `autos` to `autos-material-ui`
       - Updated image names: `autos-material-ui-frontend` and `autos-material-ui-backend`
       - Changed dev port from 4200 to 4202 (preserving 4200 for original AUTOS, 4201 for AUTOS-PrimeNG)
       - Shared backend and Elasticsearch with original AUTOS
       - Updated all documentation (CLAUDE.md, developer-environment.md)
       - Removed obsolete documentation files
     ```

9. **Footer Metadata**
   - Last Updated: `2025-11-05`
   - Version: `1.0.0 (AUTOS-Material-UI)`
   - Forked From: `AUTOS v1.6.2 (NG-ZORRO implementation)`
   - Update final line to reference AUTOS-Material-UI project

### Task 3: Update developer-environment.md
**File:** `developer-environment.md`

Perform the same comprehensive updates as CLAUDE.md:

#### Header Updates
- Title: `AUTOS-Material-UI Development Environment Setup Procedure`
- Document Version: `1.0`
- Date: `2025-11-05`
- Add note: "This is the Material UI implementation fork of AUTOS. Port 4202 is used for dev (4200 reserved for original AUTOS, 4201 for AUTOS-PrimeNG)."

#### Throughout the Document
- Update all paths from `autos` to `autos-material-ui`
- Update all namespaces from `autos` to `autos-material-ui`
- Update all image names with `autos-material-ui` prefix
- Update all container names with `autos-material-ui` prefix
- Update port from `4200` to `4202` in all commands
- Update URLs from `autos.minilab` to `autos-material-ui.minilab`
- Update kubectl commands with namespace `autos-material-ui`

#### Specific Updates
1. **Overview section:** Update step 1 to reference "AUTOS-Material-UI" containers
2. **Prerequisites:** Update Elasticsearch note to mention shared with original AUTOS
3. **Phase 1-4:** Update ALL bash commands and examples throughout
4. **Verification Checklist:** Update all commands
5. **Access Points Summary:** Update all URLs and service names
6. **Key Configuration Details:**
   - Update Dev Port note to mention 4202 and Material UI components
   - Update Ingress Routing host
7. **Development Workflows:** Update all commands
8. **Troubleshooting:** Update all commands and examples
9. **Footer:**
   - Last verified: `2025-11-05`
   - Version: `1.0 (AUTOS-Material-UI)`
   - Forked From: `AUTOS v2.0`

### Task 4: Delete Obsolete Documentation Files
**Action:** Remove all markdown and text files in the root directory EXCEPT:
- `CLAUDE.md`
- `developer-environment.md`
- `SETUP-INSTRUCTIONS-FOR-CLAUDE.md` (this file)

Expected files to delete (if they exist):
- `autos-data-sources-model.md`
- `autos-gitlab-workflow.md`
- `autos-personas-features.md`
- `autos-project-overview.md`
- `autos-synthetic-data.md`
- `COMPREHENSIVE-PROJECT-OVERVIEW.md`
- `NEXT-SESSION.md`
- `autos-dev-setup.txt`
- Any other obsolete documentation files

---

## Implementation Strategy

### Use TodoWrite Tool
Create a todo list with these items:
1. Update frontend/Dockerfile.dev to use port 4202 instead of 4200
2. Update CLAUDE.md: paths, UI library (Material UI), port 4202, image names
3. Update developer-environment.md: paths, port 4202, image names
4. Delete obsolete documentation files (keeping only CLAUDE.md and developer-environment.md)

### Mark Tasks as Completed
- Mark each task as `in_progress` before starting
- Mark as `completed` immediately after finishing

---

## Reference Example

The AUTOS-PrimeNG fork was completed successfully and can serve as a reference:
- **Location:** `/home/odin/projects/autos-prime-ng/`
- **Port used:** 4201
- **UI Library:** PrimeNG
- **Files updated:** Same three files (Dockerfile.dev, CLAUDE.md, developer-environment.md)

You can compare the changes made in that repository to understand the pattern, but remember:
- **Port for THIS repo:** 4202 (NOT 4201)
- **UI Library for THIS repo:** Angular Material UI (NOT PrimeNG)
- **Name for THIS repo:** autos-material-ui (NOT autos-prime-ng)

---

## Verification

After completing all tasks, verify:
1. ✅ `frontend/Dockerfile.dev` exposes port 4202
2. ✅ `CLAUDE.md` references Material UI and port 4202 throughout
3. ✅ `developer-environment.md` references Material UI and port 4202 throughout
4. ✅ All paths updated to `/home/odin/projects/autos-material-ui/`
5. ✅ All image names use `autos-material-ui` prefix
6. ✅ All namespaces use `autos-material-ui`
7. ✅ All URLs use `autos-material-ui.minilab`
8. ✅ Only 3 documentation files remain in root: CLAUDE.md, developer-environment.md, and this file

---

## Final Notes

- **Be thorough:** Every instance of `autos` in paths/names/URLs needs updating
- **Be consistent:** Use `autos-material-ui` (with hyphens) throughout
- **Be accurate:** Port 4202 specifically (not 4200, not 4201, not 4203)
- **Be complete:** Update EVERY section of both documentation files

Once you complete these tasks, the AUTOS-Material-UI repository will be properly configured and ready for development with Angular Material UI components on port 4202.

---

**Document Created By:** Claude (autos-prime-ng session)
**For Use By:** Claude (autos-material-ui session)
**Status:** Ready for implementation
