### Profiles

This page lists all the profiles defined in this Implementation Guide.

#### MyPatient Profile

The MyPatient profile extends the base FHIR Patient resource with the following constraints:

- **Name**: Required and must be supported (1..* MS)
  - Ensures that all patient records include at least one name
  - This is marked as Must Support to indicate systems should be capable of handling this element

This profile demonstrates basic profiling concepts including:
- Cardinality constraints
- Must Support flags
- Profile inheritance from base FHIR resources

See the [Artifacts](artifacts.html) page for the full profile definition.