# Alexandre Santos

Selected projects from my Master's and Bachelor's in Informatics and Computing Engineering at FEUP.

## Research

### [SecureDAL](https://github.com/AlexTrofalealeo/SecureDAL)

Open-source Python SDK that extends the Apache OpenDAL Python binding with transparent tamper detection for data stored in different backends. It works as a drop-in replacement for OpenDAL and has a modular architecture: the current version uses IPFS as the external immutable storage and SQLite as the mapping layer. It started from my Master's dissertation and led to a research paper, and was validated with tamper detection tests and performance benchmarks.

> **Technologies:** Python, Apache OpenDAL, IPFS, SQLite, Docker Compose

## Master's projects

### 3D Graphics in the Browser ( [SGI-FEUP](https://github.com/AlexTrofalealeo/SGI-FEUP) : Interactive Graphics Systems )

Interactive 3D applications built with Three.js, from a hand-modeled scene to a complete racing game.

#### [Estádio do Dragão VIP Box](https://github.com/AlexTrofalealeo/SGI-FEUP/tree/main/tp1)

A 3D scene of a VIP box at FC Porto's Estádio do Dragão, with furniture and decorations modeled from primitives, NURBS surfaces and custom geometries, and the club's mascots. It has multiple light types with shadows, textures and a GUI to control the camera and lights.

> **Technologies:** Three.js, JavaScript

#### [JSON Scene Renderer](https://github.com/AlexTrofalealeo/SGI-FEUP/tree/main/tp2)

A custom JSON scene format with its own parser and a rendering engine that builds the Three.js scene graph dynamically. The scene it renders is the FC Porto dressing room, with benches, cabinets, personalized shirts, a TV with video texture and a NURBS trophy. The engine supports several camera and light types, level of detail, bump mapping and mipmaps.

> **Technologies:** Three.js, JavaScript, JSON scene format, custom parser and renderer

#### [Hot Air Balloon Racing Game](https://github.com/AlexTrofalealeo/SGI-FEUP/tree/main/tp3)

A 3D racing game against an AI balloon on a spline-defined track, with power-ups, animated obstacles, collision detection and a menu-driven game flow. It uses custom shaders, keyframe animation, picking, a particle system for fireworks and spritesheet text.

> **Technologies:** Three.js, JavaScript, GLSL shaders

### Distributed Shopping List ( [SDLE-FEUP](https://github.com/AlexTrofalealeo/SDLE-FEUP) : Large Scale Distributed Systems )

A distributed shopping list system with eventual consistency. Servers form a hash ring: each list is assigned to a server by consistent hashing and replicated to the next servers on the ring. Concurrent edits from different clients converge with a CRDT (last-writer-wins map). Servers use gossip messages for failure detection, and a proxy routes requests and merges replicas on reads. A web frontend lets users work with their lists.

> **Technologies:** Python, ZeroMQ, SQLite, FastAPI, CRDTs, consistent hashing (SHA-256)

### MovieHub ( [PRI-FEUP](https://github.com/AlexTrofalealeo/PRI-FEUP) : Information Processing and Retrieval )

A movie search system built end to end in three stages:

- **Data pipeline (Milestone 1):** movie data collected from the TMDB API and by scraping IMDB and Rotten Tomatoes ratings, then cleaned, normalized into a relational structure, aggregated and analysed.
- **Keyword search (Milestone 2):** a Solr search engine with a custom text-analysis schema and ranking boosted by field, popularity, rating and recency, evaluated with relevance judgments (Precision@10, MAP, nDCG).
- **Semantic search and web app (Milestone 3):** sentence embeddings indexed in Solr for vector search, served by an API and a React interface with filters and keyboard navigation, and compared against the boosted ranking.

> **Technologies:** Python, pandas, BeautifulSoup, Apache Solr (BM25, kNN / HNSW), Docker, sentence-transformers, trec_eval, FastAPI, React, Vite, Tailwind CSS, Radix UI

### Oracle Database Projects ( [TBD-FEUP](https://github.com/AlexTrofalealeo/TBD-FEUP) : Database Technologies )

Two projects exploring Oracle features over Portuguese public data.

#### [Election Data Querying and Optimization](https://github.com/AlexTrofalealeo/TBD-FEUP#project-1---sql-querying-and-optimization-over-election-data-grade-19420)

Queries over Portuguese election data, comparing three schema variants (plain tables, keys only, indexed) to measure how keys and indexes affect execution plans, including B-tree versus bitmap indexes.

> **Technologies:** SQL, Oracle Database, SQL Developer

#### [Municipal Finance Object-Relational Model](https://github.com/AlexTrofalealeo/TBD-FEUP#project-2---exploring-object-relational-database-models-grade-19820)

An Oracle object-relational model of municipal finance data, with a geographic type hierarchy (country, NUT I to III, municipality), REF navigation, nested tables and member functions, plus its translation to the relational model and generated test data.

> **Technologies:** SQL, Oracle object-relational features (object types, REF, nested tables), Python

### Data Management and Analysis Projects ( [Seminars-FEUP](https://github.com/AlexTrofalealeo/Seminars-FEUP) : Seminars )

A metadata and linked data project, and a data analysis and machine learning study on music charts.

#### [UNESCO World Heritage Metadata Application Profile](https://github.com/AlexTrofalealeo/Seminars-FEUP#rdm-research-data-management)

A Metadata Application Profile for UNESCO World Heritage Sites following the FAIR principles of research data management. It defines a custom RDF vocabulary for the sites, validates the data with SHACL shapes, and transforms the cleaned and enriched UNESCO CSV dataset into validated RDF/Turtle published as a knowledge graph. This work later led to a conference paper, currently under review, which I co-authored at a professor's invitation.

> **Technologies:** RDF, Turtle, SPARQL, SHACL, Python

#### [What Makes a Good Summer Song?](https://github.com/AlexTrofalealeo/Seminars-FEUP#tdbm-the-data-behind-the-music)

An analysis of Spotify global charts to find which audio features distinguish summer hits. It combines data cleaning, exploratory analysis with statistical hypothesis tests, and classifiers that predict whether a track is a summer hit, with feature importance analysis to show which characteristics matter most.

> **Technologies:** Python, Jupyter Notebook, pandas, NumPy, scikit-learn, SciPy, matplotlib, seaborn

### Speech2Req ( [DS-FEUP](https://github.com/AlexTrofalealeo/DS-FEUP) : Large Scale Software Development )

A web application that combines browser speech recognition with Google's Gemini model to help with requirements engineering: users speak or type a project description and get structured requirements back. It has a chat interface with persistent context and chat history, and was one of the assistants in a class-wide project on AI for software development.

> **Technologies:** React, Vite, Tailwind CSS, Radix UI, Node.js, Express, Google Generative AI (Gemini), Web Speech API, Docker

### Factory Production Planning ( [Optimization-FEUP](https://github.com/AlexTrofalealeo/Optimization-FEUP/tree/main#project) : Optimization )

A production planning model for a multi-product factory over a four-week horizon. It decides when to produce each order, minimizing delay, failure and setup costs under capacity and setup limits, with variants for maintenance weeks, overtime, perishable products and split production.

> **Technologies:** IBM ILOG CPLEX (OPL), mixed-integer linear programming

## Bachelor's projects

### NewsNet ( [LBAW-FEUP](https://github.com/AlexTrofalealeo/LBAW-FEUP) : Database and Web Applications Laboratory )

A collaborative news web platform where users create, vote on and comment on news posts, follow users and categories, and receive notifications. It has a reputation system, content reporting and moderation tools. The project was developed through requirements, database and architecture specifications before the final product.

> **Technologies:** PHP, Laravel, PostgreSQL (triggers, transactions, indexes), Blade, HTML, CSS, JavaScript, Docker

### Secure Distributed Chat ( [CPD-FEUP](https://github.com/AlexTrofalealeo/CPD-FEUP/tree/main#assignment-2--secure-distributed-chat-system-with-ai-rooms-grade-17620) : Parallel and Distributed Computing )

A secure multi-user chat system with registration, session tokens, chat rooms and AI rooms, where each AI room runs a local language model with a user-defined system prompt. The server handles every client on a virtual thread, and all traffic is encrypted.

> **Technologies:** Java, SSL/TLS, Ollama (local LLM), Docker

### Ticket Manager ( [LTW-FEUP](https://github.com/AlexTrofalealeo/LTW-FEUP) : Web Languages and Technologies )

A support ticket system with admin, agent and client roles, departments, FAQs, notifications, hashtags and a statistics dashboard.

> **Technologies:** PHP, SQLite, HTML, CSS, JavaScript

### Search and Machine Learning Projects ( [IA-FEUP](https://github.com/AlexTrofalealeo/IA-FEUP) : Artificial Intelligence )

A search-based puzzle solver and a machine learning classifier.

#### [Sokobond Solver](https://github.com/AlexTrofalealeo/IA-FEUP#a1---sokobond-ai-solver-grade-1820)

A playable implementation of the Sokobond puzzle game with an AI solver. It compares BFS, DFS, iterative deepening, greedy search and A* with two heuristics, including one based on minimum spanning trees.

> **Technologies:** Python, Pygame

#### [Spruce Tree Detection](https://github.com/AlexTrofalealeo/IA-FEUP#a2---spruce-tree-type-detection)

A classification project that predicts whether spruce is the predominant tree type from cartographic data. It handles class imbalance with SMOTE and compares five models with grid search and stratified cross-validation, ranked by F1 score.

> **Technologies:** Python, scikit-learn, pandas, imbalanced-learn, Jupyter Notebook

### Prolog and Haskell Projects ( [PFL-FEUP](https://github.com/AlexTrofalealeo/PFL-FEUP) : Functional and Logic Programming )

A board game with AI in Prolog and a compiler in Haskell.

#### [Traxit](https://github.com/AlexTrofalealeo/PFL-FEUP/tree/main/Project1)

A terminal implementation of the Traxit board game with human and computer players, and two AI difficulty levels (random and minimax-style).

> **Technologies:** Prolog (SICStus)

#### [Imperative Language Compiler]([https://github.com/AlexTrofalealeo/PFL_projectHaskell](https://github.com/AlexTrofalealeo/PFL-FEUP#p2---haskell-compiler-for-imperative-language))

A compiler and stack-machine simulator for a small imperative language with arithmetic and boolean expressions, assignments, conditionals and loops, including a lexer and a recursive-descent parser.

> **Technologies:** Haskell

### Data Structures and Graph Algorithms ( [AED-FEUP](https://github.com/AlexTrofalealeo/AED-FEUP) : Algorithms and Data Structures )

A scheduling application built on data structures, and a flight network tool built on graph algorithms.

#### [Student Class Management](https://github.com/AlexTrofalealeo/AED-FEUP#p1---student-class-management-system)

A console application for student enrollment, class schedules and schedule change requests. It checks schedule compatibility and class balance, and keeps an undo history of the changes, with lookups by binary search over sorted collections.

> **Technologies:** C++, CSV parsing

#### [Airline Route Management](https://github.com/AlexTrofalealeo/AED-FEUP#p2---airline-route-management-system)

A graph application for a global airline network, with algorithms for routes with the fewest stops, longest trips, essential airports (articulation points) and reachability within a number of stops. It also finds the nearest airports by coordinates.

> **Technologies:** C++, templated graph class, BFS, DFS, topological sort, Tarjan's algorithm, Haversine formula

### Networking Projects ( [RCOM-FEUP](https://github.com/AlexTrofalealeo/RCOM-FEUP) : Computer Networks )

A link-layer protocol over a serial port and an FTP client with network configuration.

#### [Serial Port Data Link Protocol](https://github.com/AlexTrofalealeo/RCOM-FEUP#t1---serial-port-data-link-protocol)

A reliable link-layer protocol over a serial port, with HDLC-style framing, byte stuffing, stop-and-wait retransmission and error control, used to transfer files.

> **Technologies:** C (POSIX), termios, signals, state machines

#### [FTP Client and Network Configuration](https://github.com/AlexTrofalealeo/RCOM-FEUP#t2---ftp-client--network-configuration)

An FTP client with passive-mode downloads, plus scripts that configure a multi-subnet lab network with VLAN bridging on MikroTik RouterOS and static routing on Linux hosts.

> **Technologies:** C, TCP sockets, Linux networking, MikroTik RouterOS, shell scripts
