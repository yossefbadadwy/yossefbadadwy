<div align="center">

![Yossef Badadwy, Software Engineer](banner.svg)

![typing](https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&center=true&vCenter=true&width=600&lines=Software+Engineer;Web+%7C+Mobile+%7C+Desktop;Problem+Solver)

[![Email](https://img.shields.io/badge/EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yossefbadadwy@gmail.com)
[![GitHub](https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yossefbadadwy)

</div>

## 👨‍💻 About Me

- 🎓 Graduate of the Faculty of Computers and Information, Benha National University
- 🚀 I build websites, applications and software systems
- 🧠 Interested in algorithms, system design and clean code

## 🧰 Tech Stack

**Languages**

![languages](https://skillicons.dev/icons?i=py,java,c,cpp,cs,js,ts,php,dart,kotlin,swift,go&perline=12)

**Web and Mobile**

![web](https://skillicons.dev/icons?i=html,css,sass,bootstrap,tailwind,react,nextjs,vue,angular,flutter,androidstudio&perline=12)

**Back End and Databases**

![backend](https://skillicons.dev/icons?i=nodejs,express,django,flask,fastapi,laravel,spring,dotnet,mysql,postgres,mongodb,firebase&perline=12)

**DevOps and Tools**

![tools](https://skillicons.dev/icons?i=git,github,docker,linux,aws,azure,postman,figma,vscode,idea&perline=12)

## 🗺️ Skills Map

```mermaid
mindmap
  root((Yossef))
    Web
      React
      Next.js
      Tailwind
    Back end
      Django
      Node.js
      Laravel
      Spring
    Mobile
      Flutter
      Android
    Data
      MySQL
      PostgreSQL
      MongoDB
    DevOps
      Docker
      Linux
      AWS
    Core
      OOP
      Data Structures
      Algorithms
```
## 📌 Featured Projects

| Project | What it is | Stack |
|---|---|---|
| [Qabail Perfumes (قبائل للعطور)](https://yossefbadadwy.github.io/qabail/) | Perfume storefront with live catalog, reviews, taste advisor & admin panel ([Repo](https://github.com/yossefbadadwy/qabail)) | HTML, CSS, JS, Supabase (RLS), GitHub Pages |
| [Maze Solver](https://github.com/yossefbadadwy/maze-solver) | Maze solving GUI that compares BFS, DFS and A* | Python, Tkinter |

## 🔍 How A* finds the path

```mermaid
flowchart LR
  A[Start cell] --> B[Take the cell with the lowest f = g + h]
  B --> C{Goal?}
  C -- yes --> D[Rebuild the path]
  C -- no --> E[Add or update its neighbors]
  E --> F{Cells left?}
  F -- yes --> B
  F -- no --> G[No path]
