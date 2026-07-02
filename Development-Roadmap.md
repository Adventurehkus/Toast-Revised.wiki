# 🚧 Development Strategy & Roadmap

Toast Revised follows a structured development process to ensure every release is stable, consistent, and ready for everyday use. New features, optimizations, and fixes are thoroughly tested before becoming part of a public release.

---

## Development Workflow

Every release follows the same general process:

```mermaid
graph LR
    A[Develop & Test on Fabric] --> B[Verify Stability & Performance]
    B --> C[Port Changes to Quilt]
    C --> D[Release Stable Builds]
    D --> A
```

### 1. Fabric Development

New features, optimizations, and bug fixes are developed and tested on **Fabric** first. This serves as the primary development platform.

### 2. Stability Verification

Before a release is published, changes are tested to ensure they provide the expected performance improvements and do not introduce regressions or compatibility issues.

### 3. Quilt Support

Once the Fabric version is considered stable, the same changes are ported to **Quilt**, keeping both loaders as consistent as possible.

### 4. Stable Release

After testing is complete, new releases are published for both supported platforms.

---

## Project Goals

Toast Revised is developed with a few long-term goals in mind.

### Version Support

Support is focused on stable Minecraft releases. New Minecraft versions will be supported as they become practical for long-term use.

### Feature Parity

Fabric and Quilt releases aim to provide the same features, performance improvements, and overall experience whenever possible.

### Stability First

Experimental snapshots are not supported. Development focuses on stable Minecraft releases to provide a reliable experience for players.