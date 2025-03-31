# ADR 04: React Router DOM

## Decision
We decided to use `react-router-dom` because it provides a simple and efficient way to manage client-side routing in our application.

## Status
Accepted

## Consequences
- Enables declarative routing, making navigation within the app more intuitive.
- Ensures smooth transitions between views without requiring full page reloads.
- Integrates seamlessly with React components, allowing route-based rendering.

## Risks
- Initial learning curve for advanced features such as dynamic routes and nested routing.
- Potential dependency on a specific library, which could require refactoring in case of future changes.
