Based on the analysis of the repository structure and Claude Code's native capabilities, here is the system architecture and breakdown of how the course prompts Claude to navigate the lesson plan.

### **Core System Architecture**

The course is designed as a **file-based interactive application** that runs entirely within the Claude Code CLI. It relies on a "hub-and-spoke" architecture where a central configuration file controls the flow, and local markdown files provide the specific lesson scripts.

#### **High-Level Skeleton**

```markdown
claude-code-pm-course/
├── CLAUDE.md                         # [Global Brain] Project memory & global rules
├── .claude/
│   └── commands/                     # [Navigation Triggers] Custom slash commands
│       ├── start-1-1.md              # Logic for "/start-1-1"
│       └── start-1-2.md              # Logic for "/start-1-2"
├── course-materials/
│   └── course-structure.json         # [The Router] Source of truth for module sequence
├── company-context/                  # [Static Database] The fictional "TaskFlow" company
│   ├── COMPANY.md
│   ├── PRODUCT.md
│   └── PERSONAS.md
├── lesson-modules/                   # [Content Modules] Self-contained lesson scripts
│   ├── 1.1-welcome/
│   │   ├── CLAUDE.md                 # [Local Script] The "teacher" instructions for this module
│   │   └── REFERENCE_GUIDE.md        # [Textbook] Static reading material
│   └── 1.2-visualizing-files/
└── your-work/                        # [User Workspace] Sandbox for user output
```

***

### **Component Breakdown**

#### **1. The Router: `course-materials/course-structure.json`**
This file is the central nervous system of the course. It acts as a registry that maps every module to its corresponding file paths and slash commands. [github](https://github.com/carlvellotti/claude-code-pm-course/blob/main/CLAUDE.md)
*   **Function:** It defines the "Next" and "Previous" logic. When a user finishes a lesson, Claude checks this JSON to know which command to suggest next (e.g., "Module complete! Type `/start-1-2` to continue").
*   **Content:** It likely contains a schema array of objects, where each object has properties like `id`, `title`, `slash_command`, `script_path`, and `dependencies`.

#### **2. The Global Brain: `CLAUDE.md` (Root)**
This file acts as the **Project Memory**. In Claude Code, `CLAUDE.md` is automatically loaded into the context of every session. [news.aakashg](https://www.news.aakashg.com/p/carl-vellotti-podcast)
*   **Prompting Mechanism:** It contains "System Instructions" such as:
    *   *Persona:* "You are an expert Product Management instructor."
    *   *Constraints:* "Never modify files in `lesson-modules/`."
    *   *Context Awareness:* "Always check `course-structure.json` to see where the user is in the curriculum."

#### **3. The Triggers: Custom Slash Commands**
The course uses custom slash commands (e.g., `/start-1-1`) to trigger navigation. These are likely stored as markdown files in a hidden `.claude/commands/` directory or defined as aliases in the root `CLAUDE.md`. [platform.claude](https://platform.claude.com/docs/en/agent-sdk/slash-commands)
*   **How it works:** When you type `/start-1-1`, it executes a pre-written prompt that tells Claude: "Load the context from `lesson-modules/1.1-welcome/` and begin the lesson."

#### **4. The Lesson Scripts: `lesson-modules/*/CLAUDE.md`**
Each lesson folder has its own `CLAUDE.md`. When a user enters a specific module, Claude focuses on this local file. [ccforpms](https://ccforpms.com/fundamentals/welcome)
*   **The "Script":** This file contains the step-by-step logic for the lesson. It prompts Claude to:
    1.  **Read:** Ingest the `REFERENCE_GUIDE.md` for that module.
    2.  **Instruct:** Output the first exercise to the user.
    3.  **Verify:** Wait for user input (e.g., "Create a file named `strategy.md`") and then check if the file exists and matches criteria before moving to step 2.

***

### **Navigation Mechanism: How the Prompts Work**

The navigation relies on **Context Swapping**. Here is the explanatory flow of how a file prompts Claude to move around the lesson plan:

1.  **User Trigger:** The user types `/start-1-2`.
2.  **Command Execution:** Claude detects this as a defined command (linked to `course-structure.json`).
3.  **Context Loading (The "Prompt"):** The command executes a prompt similar to this:
    > *"Switch context to Module 1.2. Read `lesson-modules/1.2-visualizing-files/CLAUDE.md`. Adopt the instructions in that file as your primary goal. Ignore previous lesson instructions. Begin by welcoming the user to Module 1.2."*
4.  **Step-by-Step Guidance:**
    *   Claude reads the **local** `CLAUDE.md`.
    *   It sees a rule: *"Step 1: Ask user to list files in `company-context/`."*
    *   It executes this instruction.
    *   It waits for user output.
    *   It compares the result against the "Success Criteria" defined in the local markdown file.
5.  **Completion & Routing:** Once the local script's steps are done, the file prompts Claude to say: *"Module complete. detailed in `course-structure.json`, the next module is 1.3. Please type `/start-1-3` to proceed."*

### **Why this architecture matters**
This structure turns the LLM into a **State Machine**. By isolating lesson logic into individual folders (`lesson-modules/`) and using a central registry (`course-structure.json`), the course prevents "context pollution"—ensuring Claude doesn't get confused by instructions from Lesson 1.1 while you are trying to complete Lesson 5.0.