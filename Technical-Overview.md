#1. Overview
ContractStandards consists of Checklists, Contracts and Clauses, along with several modules company. ContractStandards is based on technology platforms flexible and can be implemented independently.

The purpose of this paper is to discuss the architectural specifications and technical requirements of ContractStandards. It is not intended that the features and functions of software detail, except what collaterally refers to the technical requirements and architecture description. This document is intended primarily for use by IT professionals who seek to understand the technical and construction solution ContractStandards program requirements.

## 1.1. Assumptions
* End-users almost exclusively use workstations running Microsoft Windows-based operating systems or have at least some Windows-based workstations available.
* IT departments prefer browser-based solutions that require zero deployment of installed code to the end-user workstation. Some deployment of code is acceptable for users who need special tools such as system administrators.

## 1.3. ContractStandards Solution
### 1.3.1 The Basics
To solve the many technical and commercial and adhere to the requirements and challenges assumptions, a product based on the Microsoft .NET Framework platform on which to build ContractStandards server solution is selected. ContractStandards is a web application that is pure Microsoft Windows-based tools are written in MVC 5 .NET and require the Microsoft .NET Framework with Microsoft SQL Server database as the backend. ContractStandards the end user accesses through a browser using an HTML-based user interface. For optimal user experience, applications must be run using a screen resolution of 1024x768 or higher.

# Architecture Overview and Infrastructure
ContractStandards architecture has several server components necessary and numerous optional components. Depending on the intended use, these components are installed on the same hardware. The main components are:
* Web Server - Web server component (although technically optional) is generally required in an IT infrastructure to proxy requests from the browsers of end users in the application server .NET Framewrok.
* Internet Information Services - The application server that works Framewrok NET application and provides the HTML content in the end user's browser.
* Database server - ContractStandards is compatible with Microsoft SQL Server as the back-end database. All ContractStandards data is stored in the chosen database.