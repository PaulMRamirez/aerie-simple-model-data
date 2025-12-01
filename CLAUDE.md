# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a PlanDev mission model for spacecraft data management. It provides a reusable, multi-mission data management model for the [NASA AMMOS PlanDev framework](https://github.com/NASA-AMMOS/plandev). The model simulates data storage, playback, prioritization, and deletion for spacecraft operations planning.

## Build Commands

```bash
# Build the project (creates JARs in model/build/libs and demo/build/libs)
./gradlew build --refresh-dependencies

# Run tests
./gradlew test

# Start local PlanDev instance (requires Docker Desktop running)
docker compose up -d

# Stop PlanDev
docker compose down
```

## Project Structure

- **model/** - Core reusable data model library
  - `gov.nasa.jpl.plandev_data.Bucket` - Generic container for data volumes with prioritization
  - `gov.nasa.jpl.plandev_data.Data` - Main data management class
  - `gov.nasa.jpl.plandev_data.activities/` - Activity definitions (ChangeDataGenerationRate, GenerateData, PlaybackData, DeleteData, ReprioritizeData)
- **demo/** - Example mission model demonstrating integration
  - `demosystem.Mission` - Top-level mission class
  - `demosystem.Configuration` - Mission configuration
  - `demosystem.activities/` - Demo-specific activities (SetPlaybackDataRate, SetMaxVolume)
- **docs/** - Model behavior documentation
- **demo.jar** - Pre-built demo model for quick testing
- **sample-plan.json** - Sample plan for testing with plandev-cli
- **DataModelBasicView.json** - Pre-built PlanDev timeline view

## Key Architecture

### Activity Pattern
Activities use PlanDev annotations:
- `@ActivityType` - Declares an activity class
- `@Export.Parameter` - Declares activity parameters
- `@Export.WithDefaults` - Marks the default constructor

### Resource Pattern
Resources are declared using Merlin framework primitives:
- `MutableResourceDouble` for mutable numeric values
- Polynomial resources for continuous changes over time

### Integration Pattern
Mission models integrate the data model by:
1. Creating a `Data` instance in the Mission class
2. Passing discrete resources for datarate and max volume
3. Registering activities from `gov.nasa.jpl.plandev_data.activities`

## Dependencies

- Java 21 (OpenJDK Temurin recommended)
- PlanDev framework version 2.7.0
- Requires `GITHUB_USER` and `GITHUB_TOKEN` environment variables for Maven package access

## Testing

The project uses JUnit Jupiter with:
- Google Truth assertions (`com.google.truth`)
- PlanDev's `merlin-framework-junit` for simulation testing

Run tests with: `./gradlew test`
