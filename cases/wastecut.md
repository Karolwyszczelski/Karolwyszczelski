[← Karol Wyszczelski](../README.md)

# Wastecut / Rozkrój

My father designs kitchens in PRO100. Before quoting a job, he worked out the parts and how to cut them from stock boards by hand. I built a separate workbench where he can enter part dimensions, quantities and materials, calculate a feasible cutting plan and export a workshop PDF. The workflow starts with the parts list.

## Designing around the cuts a saw can make

I built the editor in React and Next.js and wrote the optimizer in TypeScript. The editor sends the project to a Web Worker so the search runs away from the UI thread. Zod validates the incoming project, including the stock and part definitions. The optimizer expands each quantity into individual pieces and tests different placement orders within a time budget. It respects available stock, material, grain direction and permitted rotation.

The result is a tree of guillotine cuts. Each cut splits the current rectangular piece and accounts for the strip of material removed by the saw. The solver uses integer units of 0.01 mm for the geometry. A separate validator checks the resulting tree. The search is heuristic, so the plan is a feasible candidate under the model and the interface can report unplaced parts when the search yields a partial result.

## One result for the workbench and PDF

The SVG workbench and pdfmake report use the same validated plan. Changing a cutting input such as kerf makes the existing plan stale and requires recalculation before report export. IndexedDB stores local projects, so the workflow can run without an account.

## Reproduced kitchen sample

I loaded the built-in kitchen example with four entries and 13 individual parts, ran the optimizer with a 3.2 mm kerf and exported the complete report. The rerun matched the historical test: **13 of 13 parts placed across two of four available boards, zero unplaced**. The first board carries nine cabinet sides and shelves. The second carries four fronts. You can check both board layouts and all 13 placements in the PDF.

The screenshot and report use sample data. The workbench and PDF are in Polish.

[Open the five-page sample PDF](assets/wastecut-sample.pdf) · [View the full-size workbench](assets/wastecut-workbench.png)

![Wastecut workbench with four parts-list entries, a cutting layout and counters showing 13 of 13 parts placed across two boards](assets/wastecut-workbench.png)
