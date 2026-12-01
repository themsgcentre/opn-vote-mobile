# OPN Vote Mobile

A mobile application for [opn.vote](https://www.opn.vote/), a blockchain-based e-voting framework.

## Overview

OPN Vote Mobile aims to make participating in opn.vote petitions and referendums more accessible by providing a dedicated mobile application.

The app brings all essential voting credentials together in one place, including the **Voting Key** and **Election Permit**, allowing users to conveniently manage their voting materials and participate in online votes directly from their mobile devices.

## Background & Motivation

This project was developed as part of an academic study project. Its primary goal is to explore mobile approaches to electronic voting and contribute to ongoing research and development in the field of **e-voting**.

By combining mobile accessibility with the opn.vote framework, the project investigates how participation in digital democratic processes can be made simpler and more user-friendly.

## Structure

```text
.
├── opn-vote-mobile/
│   ├── opn-vote-mobile/
│   │   └── src/
│   │       ├── assets/        # Static assets
│   │       ├── css/           # Stylesheets
│   │       └── js/            # JavaScript files
│   │
│   └── src/
│       ├── app/               # Application modules and components
│       ├── assets/            # Application assets
│       ├── environment/       # Environment configuration
│       └── themes/            # UI themes and styling
│
├── jwt-server/                # JWT authentication server
├── package.json
├── package-lock.json
├── LICENSE
└── .gitignore
```

## License

This project is licensed under the [MIT License](LICENSE).
