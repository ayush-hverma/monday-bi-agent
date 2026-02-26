# Decision Log: Monday.com Business Intelligence Agent

## 1. Project Overview & Objective
The primary objective was to build an AI-driven Business Intelligence (BI) agent designed for founders and executives. The agent integrates with live Monday.com boards (Work Orders and Deals) to provide real-time, data-driven insights. Key challenges included handling "messy" data, ensuring low-latency responses within API limits, and providing a premium, transparent user experience with visible action traces and advanced visualizations.

## 2. Technical Stack Rationale

### Frontend: Vite + React
*   **Rationale**: Vite was chosen over Next.js for its extreme speed in development (HMR) and lightweight footprint for a single-page application. React's component-based architecture allowed for independent development of the Chat and Visualization layers.
*   **Styling**: Vanilla CSS was used for highly customized, high-end "glassmorphic" designs that feel more premium than standard utility-first Frameworks for an executive-facing tool.

### Backend: Node.js + Express
*   **Rationale**: A separate backend allows for better security (hiding API keys), managing CORS, and centralizing the normalization logic before data hits the AI.
*   **AI Engine**: Google Gemini 1.5 Flash (via `gemini-flash-latest`). 
    *   **Decision**: Initially, Gemini 2.0 was tested but hit quota limits and 400 errors due to stricter history requirements. 1.5 Flash was chosen for its stability, large context window (1M+ tokens), and cost-efficiency in a free tier environment.

### Visualization Layer: Recharts & TanStack Table
*   **Rationale**: Recharts provides a declarative, React-friendly way to render responsive charts. TanStack Table was chosen for its headless nature, allowing for complex data grids without sacrificing the premium CSS aesthetic.

## 3. Architecture & Data Strategy

### Monday.com Integration & Data Normalization
Monday.com's GraphQL API returns data in a deeply nested and varied format (e.g., status colors, numbers, dropdown labels). Our agent uses a custom normalization layer in `backend/monday.js`:
1.  **Extraction**: It flattens the `column_values` into a semantic key-value JSON object using the board's column definitions.
2.  **Cleaning**: It strips nulls and handles inconsistent text labels to ensure the AI's context window is filled with "clean" signals rather than noise.
3.  **Efficiency**: To avoid quota issues, the payload is limited to the latest 20 items per board during high-frequency queries.

### The Visualization Pipeline
To fulfill the "Dynamic Widgets" requirement, we implemented a custom regex-based parser in the frontend:
1.  **AI Instructions**: The backend prompt instructs the AI to append valid JSON blocks to its text responses.
2.  **Extraction**: The `Visualizer.jsx` component scans the response for ` ```json ` blocks.
3.  **Rendering**: If a valid schema is found (e.g., `chart` or `table`), the component dynamically switches from a markdown text view to a graphical chart or data grid.
4.  **Transparency**: A "Show Data" toggle maintains data integrity, allowing the user to verify the raw figures behind every chart.

## 4. Discovery & Pivot Log
*   **Pivot from Next.js**: Switched to Vite+React to simplify the build process and avoid the complexities of Next.js server actions for a rapid 6-hour prototype.
*   **Model Optimization**: Discovered that free-tier `gemini-2.0-flash` has stricter rate limits. Optimized the prompt by stripping `null` values from JSON, which reduced token usage per request by ~40%, effectively increasing our "requests per minute" capacity.
*   **Validation Fix**: Resolved a `GoogleGenerativeAIError` by implementing strict role-based history filtering, ensuring the conversation always begins with a `user` role as required by the Gemini SDK.

## 5. Security & Data Quality
*   **CORS**: Restricted to the local frontend origin to prevent unauthorized API access.
*   **Environment Variables**: All sensitive keys (Monday, Gemini) are strictly stored in `.env` and excluded via `.gitignore`.
*   **Caveat Management**: The system instruction explicitly tells the AI to mention if certain board columns are empty or if the data feels inconsistent, ensuring founders aren't misled by incomplete information.

## 6. Future Roadmap for Production
1.  **OAuth Integration**: Replace static API keys with Monday.com OAuth for individualized board access.
2.  **Function Calling**: Implement proper Tool Use so the AI can query specific subsets of data (e.g., "Find deals > $50k") rather than fetching all items.
3.  **Persistence**: Add a database (e.g., MongoDB/PostgreSQL) to store chat history and user preferences for long-term strategic tracking.
4.  **Automated Actions**: Allow the agent to update Monday.com statuses directly from the chat interface (e.g., "Mark this deal as Closed Won").
