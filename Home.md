PLC Studio
Learn PLC programming, then build it visually.

PLC Tutorial
https://plc-programming.vercel.app/

PLC Studio is a Next.js app with two parts:

Tutorials — a set of core PLC programming lessons (scan cycles, contacts & coils, timers, counters, analog I/O, and how to bring generated code into your own engineering software), written as MDX under src/content/tutorials.
Editor — a drag-and-drop ladder logic canvas (built on React Flow) where you place contacts, coils, timers, counters, and analog I/O blocks, wire them into rungs, name your tags, and export a ready-to-import program file.
Export targets
The editor generates IEC 61131-3 Structured Text tailored to two manufacturers:

Siemens (S7-1200/1500) — exports a .scl file for TIA Portal.
Inovance — exports a .st file for InoProShop / AutoShop.
This produces a downloadable source file you import through the vendor's own engineering software — it does not connect to or write onto a physical PLC over the network. Always review generated logic and test safely before running it against real equipment.

Getting started
npm install
npm run dev
Open http://localhost:3000/. Tutorials live at /tutorials, the editor at /editor.

Project structure
src/
  app/                 Next.js App Router pages (home, tutorials, editor)
  components/editor/   Canvas, element palette, and node UI
  content/tutorials/   MDX tutorial content
  lib/
    export/            Graph-to-Structured-Text generators (Siemens, Inovance)
    store.ts           Editor state (zustand)
    tutorials.ts        Tutorial content loading
    types.ts           Shared element/tag types
Tech stack
Next.js (App Router) · TypeScript · Tailwind CSS · React Flow · zustand · next-mdx-remote