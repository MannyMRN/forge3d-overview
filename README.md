# 🔩 Forge3D: Interactive 3D Product Viewer for CNC Shops

> CNC shops and fabricators post their parts on Instagram, but a photo can't show the whole part. Forge3D lets a shop **upload a 3D model and get a shareable link** where customers can spin the part, switch materials and tap labeled features.

**Stack:** Next.js 16 · TypeScript · Tailwind CSS v4 · three.js (react-three-fiber + drei) · Prisma · glTF tooling

> 🔒 **Overview only.** The source code is private.

<!-- 📸 Add a screenshot or GIF of the viewer: images/forge3d-viewer.gif -->

> 🤖 **How this was built:** All of the code was written by AI (Claude). I'm not presenting myself as the programmer. My part was writing the product idea and feature list, deciding how it should work, and testing it.

---

## How it works

```mermaid
flowchart LR
    M[Manufacturer] -->|upload GLB / glTF<br/>STEP / IGES| U[Upload page]
    U --> API[Upload API]
    API --> ST[(File storage<br/>local - S3-ready)]
    API --> PARSE[glTF node parser<br/>auto-suggests feature zones]
    API --> DB[(Database<br/>Prisma)]
    API -->|share link| L["/view/[modelId]"]
    C[Customer from Instagram] --> L
    L --> V[3D viewer<br/>three.js]
    V -->|anonymous view events| AN[Analytics]
    AN --> DASH[Manufacturer dashboard]
```

## Features
| Feature | Description |
|---|---|
| **3D viewer** | Orbit, zoom and spin the part in the browser, on phone or desktop |
| **Material switcher** | Preview the part in Aluminum, Steel, Carbon Fiber, Fiberglass or Epoxy Resin, each with its own spec panel |
| **Feature zones** | Highlight and label regions of the part (mounting holes, pockets, etc.). Suggestions come from the model's node structure. |
| **Share links** | Each upload gets a link ready to put in an Instagram bio or Story |
| **Analytics dashboard** | Views, time spent viewing, final material chosen and device type for each model |

## Engineering decisions
- **Storage behind an interface.** Local disk in development, with an S3-compatible driver ready for production.
- **Database schema ready for Postgres.** SQLite for development, Postgres-compatible for scale.
- **Honest stubs instead of fake features.** Converting STEP/IGES CAD files to meshes needs a real CAD kernel (OpenCascade/FreeCAD), and turntable video previews need headless GPU rendering. Both are built as interfaces that report a clear "not yet supported" status instead of pretending to work.

## Data model
`Manufacturer` → many `Model`s → each with `FeatureZone`s and `ViewEvent`s

## What I learned
- 3D on the web: glTF/GLB formats, scene graphs, materials and lighting in three.js
- Why CAD-to-mesh conversion is hard (B-rep geometry vs. triangle meshes)
- Designing software so infrastructure can be swapped in later without rewrites

---

