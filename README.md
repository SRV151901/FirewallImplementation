SecuV-DC: Virtual Datacenter Firewall Lab

SecuV-DC is a high-fidelity, interactive web simulation of a software firewall implementation within a virtualized datacenter. This "Command Center" allows users to master network segmentation, resource provisioning, and security policy enforcement through an immersive, glassmorphic interface.

 Table of Contents

Overview

Key Features

System Architecture

Lab Workflow

Technical Stack

Security Outcomes

 Overview

The SecuV-DC Manager simulates the end-to-end lifecycle of securing a virtual infrastructure. It bridges the gap between theoretical networking and practical implementation by providing a risk-free environment to configure ACLs (Access Control Lists) and validate them against simulated intrusion attempts.

 Key Features

Unified Dashboard: A single-frame "Command Center" managing resources, hardware, and logic.

Interactive Topography: Dynamic SVG network map that reacts to node provisioning and traffic flow.

Simulated Terminal: An integrated ShadowOS console for executing nmap, ping, curl, and ssh audits.

Live Resource Monitor: Real-time tracking of vRAM and system health as VMs are deployed.

Reactive UI/UX: Built with Tailwind CSS and custom CSS keyframes for a high-tech "Cyber-Sec" aesthetic.

 System Architecture

The simulation utilizes three distinct virtual entities:

Node

Type

Function

LogicWall

Firewall

Dual-interface gateway managing traffic between WAN and LAN via stateful packet inspection.

DataServ

Server

Secure internal node hosting critical business services (Apache Web Server).

ShadowOS

Auditor

Security auditing platform used to test connectivity and attempt protocol breaches.

 Lab Workflow

Resource Acquisition: Fetch verified .iso system images to the local datastore.

Infrastructure Builder: Provision virtual hardware and boot node instances into the cluster.

Network Mapping: Observe the logical flow as nodes handshake and establish routes.

Baseline Auditing: Use the terminal to identify vulnerabilities (e.g., exposed SSH ports).

Hardening Phase: Apply "Default DROP" policies to restrict unauthorized protocol access.

Technical Stack

Frontend: HTML5, Tailwind CSS

Logic: Vanilla JavaScript (ES6+)

Graphics: SVG (Scalable Vector Graphics) for topography mapping

Styling: CSS3 Keyframes (Pulse, Dash, and Blink animations)

 Security Outcomes

Upon completion, the environment validates:

Service Continuity: Port 80/443 remains accessible for legitimate business traffic.

Protocol Hardening: Port 22 (SSH) intrusion attempts result in Connection Refused due to firewall drop policies.

Developed for Cyber-Security Training and Virtual Infrastructure Education.
