# Arthur Christmas: Operation Voronoi

An interactive IB Math Applications & Interpretation (SL/HL) classroom mission control app covering Chapters 1–4 of the Oxford Course Book — culminating in a complete 6-site Voronoi diagram & Largest Empty Circle (LEC) final mission challenge.

## Quick Start (Local)
Double-click `index.html` to run completely offline in any modern browser — no build step, server, or external packages required.

## Deploy to GitHub Pages (Free)
1. Create a new public repository on GitHub (e.g. `arthur-christmas-voronoi`).
2. Upload `index.html`, `README.md`, and the `images/` folder directly to the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
5. Share the published URL (`https://<your-username>.github.io/arthur-christmas-voronoi/`) with your students!

## Folder Structure
```
arthur-christmas-voronoi/
├── index.html
├── README.md
└── images/
    ├── Arther-Sleigh.jpg
    ├── Arthur-Christmas-group.jpg
    ├── Arthur-Christmas-group2.jpg
    ├── Arthur-GrandSanta.jpg
    ├── Arthur-Letters.jpg
    ├── Arthur-reply-Gwen.jpg
    ├── Arthur-rope.jpg
    ├── arthur1.jpeg
    ├── elf.jpg
    └── Gwen-post.jpg
```

## Teacher Mission Codes
| Mission | Map Location | Topics (Oxford Book) | Unlock Code |
| :--- | :--- | :--- | :--- |
| Sheet 1 | North Pole `N(8, 14)` | Ch 1.2–1.4: Standard form, % error, bounds | `MAIL-1` |
| Sheet 2 | Vertex `V₁(8, 10)` | Ch 1.5–1.6: Right-angled trig, elevation & depression | `ROPE-30` |
| Sheet 3 | Vertex `V₃(2, 6)` | Ch 2.1–2.2: Sine & cosine rules, triangle area | `TRI-7` |
| Sheet 4 | Vertex `V₂(8, 6)` | Ch 2.3: 3D surface area & volume | `WRAP-96` |
| Sheet 5 | Cornwall Route | Ch 3.1–3.4: Summary stats, outliers, sampling, bivariate | `DATA-17` |
| Sheet 6 | Final Mission `V₄(12, 2)` | Ch 4.5: Voronoi diagrams & Largest Empty Circle | `GWEN-8` |

## Classroom Run-of-Show
- Students work in teams of 3 (Navigator on laptop, Chief Elf on GDC/equations, Runner for desk check-ins).
- Teams construct all 9 perpendicular bisectors on the printable grid and toggle them onto the interactive radar map via **Bisector Builder**.
- Each completed paper sheet earns a desk stamp and its **Mission Code** to unlock the matching node on the web app.
- Team progress persists in `localStorage`; use **↺ Reset** in the top HUD between classes.
