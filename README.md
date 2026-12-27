#  Hi, I'm Aarav Modi 


 I’m a Systems Design Engineering student at the University of Waterloo.

---

## Architecture diagram

```mermaid
flowchart TD

subgraph group_profile_readme["Profile README"]
  node_profile_readme_2["Profile README<br/>[README.md]"]
end

node_profile_visitor(("Profile visitor"))
node_github_profile_page{{"GitHub profile page"}}
node_linkedin_profile{{"LinkedIn profile"}}
node_email_inbox{{"Email inbox"}}
node_personal_website{{"Personal website"}}

node_profile_visitor -->|"views profile"| node_github_profile_page
node_github_profile_page -->|"renders README"| node_profile_readme_2
node_profile_readme_2 -->|"links to GitHub"| node_github_profile_page
node_profile_readme_2 -->|"links to LinkedIn"| node_linkedin_profile
node_profile_readme_2 -->|"links to email"| node_email_inbox
node_profile_readme_2 -->|"links to website"| node_personal_website

click node_profile_readme_2 "https://github.com/aaravhmodi/aaravhmodi/blob/main/README.md"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_profile_readme_2 toneBlue
class node_profile_visitor,node_github_profile_page,node_linkedin_profile,node_email_inbox,node_personal_website toneIndigo
```

Drawn from the code by [GitDiagram](https://gitdiagram.com/aaravhmodi/aaravhmodi), where you can explore it.

## 📫 Reach Me

GitHub   : https://github.com/aaravhmodi  
LinkedIn : https://www.linkedin.com/in/aaravhmodi  
Email    : aarav.modi@uwaterloo.ca

Website  : https://aaravmodi.ca


