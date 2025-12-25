```mermaid
%%{init: {"theme":"base","flowchart":{"nodeSpacing":80,"rankSpacing":60,"padding":18}}}%%

flowchart TB

  classDef title fill:#0f172a,stroke:#0f172a,color:#ffffff,font-weight:bold;
  classDef card fill:#f8fafc,stroke:#cbd5e1,color:#0f172a,stroke-width:1.5px;
  classDef good fill:#ecfdf5,stroke:#10b981,color:#064e3b,stroke-width:1.5px;
  classDef warn fill:#fff7ed,stroke:#fb923c,color:#7c2d12,stroke-width:1.5px;
  classDef meta fill:#fdf2f8,stroke:#ec4899,color:#831843,stroke-width:1.5px;

  T["Business Writing (Cross-Cultural)<br/>Official Letter + Email — Structure"]:::title

  %% =======================
  %% WORKFLOW (HORIZONTAL)
  %% =======================
  subgraph W["Workflow (how to write)"]
    direction LR
    W1["1) Purpose<br/>Request / Confirm / Notice / Complaint / Proposal"]:::card
    W2["2) Formality<br/>High-stakes = formal<br/>Routine = simpler"]:::card
    W3["3) Outline<br/>Context → Ask → Facts → Next step → Deadline"]:::card
    W4["4) Draft<br/>1 block = 1 idea<br/>Bullets for actions"]:::card
    W5["5) Clarity<br/>What • Who • When • Format"]:::good
    W6["6) Final check<br/>Names • dates • attachments • tone"]:::card
    W1 --> W2 --> W3 --> W4 --> W5 --> W6
  end
  style W fill:#eef2ff,stroke:#6366f1,stroke-width:2px,rx:14,ry:14

  %% =======================
  %% LETTER + EMAIL SIDE BY SIDE
  %% =======================
  subgraph DOCS["Document formats"]
    direction LR

    %% -------- Official Letter (more horizontal) --------
    subgraph L["Official Letter (Formal)"]
      direction TB

      subgraph LH["Header blocks"]
        direction LR
        L1["A) Letterhead"]:::card
        L2["B) Date"]:::card
        L3["C) Recipient"]:::card
        L4["D) Ref (opt.)"]:::card
        L5["E) Subject"]:::good
        L6["F) Salutation"]:::card
        L1 --> L2 --> L3 --> L4 --> L5 --> L6
      end
      style LH fill:#ffffff,stroke:#cbd5e1,stroke-width:1px,rx:12,ry:12

      subgraph LB["Content blocks"]
        direction LR
        L7["G) Opening<br/>context + purpose"]:::good
        L8["H) Body<br/>facts → request → terms"]:::good
        L9["I) Closing<br/>next step + deadline"]:::good
        L10["J) Closing phrase"]:::card
        L11["K) Signature"]:::card
        L12["L) Enclosures"]:::card
        L13["M) CC (opt.)"]:::warn
        L7 --> L8 --> L9 --> L10 --> L11 --> L12 --> L13
      end
      style LB fill:#ffffff,stroke:#cbd5e1,stroke-width:1px,rx:12,ry:12

      L6 --> L7
    end
    style L fill:#eef2ff,stroke:#6366f1,stroke-width:2px,rx:14,ry:14

    %% -------- Email (more horizontal) --------
    subgraph E["Email (Business)"]
      direction TB

      subgraph EH["Top blocks"]
        direction LR
        E1["1) Subject"]:::good
        E2["2) To / CC / BCC"]:::warn
        E3["3) Greeting"]:::card
        E1 --> E2 --> E3
      end
      style EH fill:#ffffff,stroke:#cbd5e1,stroke-width:1px,rx:12,ry:12

      subgraph EB["Message blocks"]
        direction LR
        E4["4) Purpose (1 line)"]:::good
        E5["5) Context (1–3 lines)"]:::card
        E6["6) Main bullets<br/>need / options / data"]:::good
        E7["7) Deadline + format"]:::good
        E8["8) Closing + signature"]:::card
        E9["9) Attachments/links"]:::card
        E4 --> E5 --> E6 --> E7 --> E8 --> E9
      end
      style EB fill:#ffffff,stroke:#cbd5e1,stroke-width:1px,rx:12,ry:12

      E3 --> E4
    end
    style E fill:#eef2ff,stroke:#6366f1,stroke-width:2px,rx:14,ry:14

  end
  style DOCS fill:#ffffff,stroke:#ffffff

  %% =======================
  %% CROSS-CULTURAL (HORIZONTAL)
  %% =======================
  subgraph C["Cross-cultural checks (before sending)"]
    direction LR
    C1["Directness<br/>low vs high context<br/>add softeners"]:::meta
    C2["Power distance<br/>titles + hierarchy<br/>CC can escalate"]:::meta
    C3["Time orientation<br/>deadlines strict vs flexible<br/>ask to confirm"]:::meta
    C4["Relationship vs task<br/>1 warm line helps<br/>(stay professional)"]:::meta
    C5["Clarity test<br/>What • Who • When • Format"]:::good
    C1 --> C2 --> C3 --> C4 --> C5
  end
  style C fill:#f8fafc,stroke:#0f172a,stroke-width:2px,rx:14,ry:14

  %% =======================
  %% CONNECTIONS
  %% =======================
  T --> W
  W6 --> L
  W6 --> E
  L13 --> C1
  E9 --> C1

