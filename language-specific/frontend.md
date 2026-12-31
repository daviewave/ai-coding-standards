# React and frontend

## Organize by ownership first

Start in the page that owns the feature. Put shared code in `global/` when multiple pages use it or it belongs to the application as a whole. Place both directories under the existing source root. In frameworks with file-based routing, keep the required route files and have them render the page components.

```text
src/
├── global/
│   ├── api/
│   │   └── httpClient.ts
│   ├── components/
│   │   ├── Button.tsx
│   │   └── Button.styles.tsx
│   ├── context/
│   │   └── SessionContext.tsx
│   ├── hooks/
│   │   └── useSession.ts
│   └── types/
│       └── Session.ts
└── pages/
    └── Candidates/
        ├── CandidatesPage.tsx
        ├── CandidatesPage.styles.tsx
        ├── components/
        │   ├── CandidateCard.tsx
        │   └── CandidateCard.styles.tsx
        ├── api/
        │   └── fetchCandidates.ts
        ├── context/
        │   └── CandidateSelectionContext.tsx
        ├── hooks/
        │   └── useCandidates.ts
        ├── state/
        │   └── candidateSelectionReducer.ts
        ├── types/
        │   └── Candidate.ts
        └── utils/
            └── formatCandidateName.ts
```

Create directories as responsibilities appear. Keep imports flowing from pages to shared code. Avoid imports from one page's internals into another page or into `global/`.

## Separate responsibilities into files

- **Page** — Compose the screen, call hooks and show the loading, error, empty and ready states.
- **Components** — Give each distinct UI element its own JSX file. Pass data and named callbacks through props.
- **Styles** — Keep styles beside the component in a matching styles file. Follow the project's styling system, such as `CandidateCard.module.css` for CSS Modules.
- **Hooks** — Coordinate React state, effects, data loading and event handlers. Return values and actions the view can use directly.
- **State** — Keep reducers, stores and selectors separate from rendering and hook orchestration.
- **Context** — Define providers and context objects for data shared across a subtree. Put consumer hooks in `hooks/`.
- **API** — Own requests, response mapping and transport errors. Keep React dependencies out.
- **Types** — Define domain models and interface contracts in named files.
- **Utilities** — Keep pure transformations in purpose-specific files.

For example, when adding candidate search, let `CandidatesPage.tsx` render the field and results. Have `useCandidates.ts` expose the query, a change handler and the result state. Put request construction in `fetchCandidates.ts`. A developer changing the endpoint can then go directly to the API file.

## Make the page read like the screen

Call hooks unconditionally at the top of the component. Give loading, failure and empty states simple returns. Keep the main JSX in display order. Extract a section when its markup hides the page structure or it owns a distinct interaction.

This page excerpt assumes the components and hook are imported. The hook exposes a single status so the page never has to decide what simultaneous loading and error flags mean.

```tsx
export function CandidatesPage() {
  const result = useCandidates();

  if (result.status === "loading") return <LoadingCandidates />;
  if (result.status === "error") return <CandidatesError onRetry={result.retry} />;
  if (result.candidates.length === 0) return <NoCandidates />;

  return (
    <CandidateList
      candidates={result.candidates}
      onSelect={result.selectCandidate}
    />
  );
}
```

## Give each state value one owner

- Keep a draft filter in a hook used by the filter component. Move it up when siblings need the same value. Use context when distant descendants need the same state.
- Store a selected candidate ID and derive the selected record from the current list. Avoid synchronizing a second copy of the record through an effect.
- In TypeScript, use a discriminated union for the hook result. Give the error variant a retry action and the ready variant the candidate list and selection action.
- Name callbacks for user intent, such as `onSelect`. Keep a multi-step handler inside the hook that owns the behavior. Define small helpers inside that handler when only it needs them. Keep React component definitions at module scope so rerenders preserve component identity.
- Run user-triggered work in event handlers. Use effects for synchronization with external systems. Keep setup and cleanup together and prevent stale search responses from replacing newer results.

Test the page through visible behavior. Cover loading, retry after failure, empty results and selection. Use semantic controls and accessible names so the same actions work by keyboard.
