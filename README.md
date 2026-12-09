# SWYNEX Cloud Computing Internship - Task 1: Design Architecture

# Project Overview
This repository contains the design architecture, processed dataset, and validation evidence for the simulated *Demo Web Deployment* task across local (11 records) and preview (13 records) environments.

## Architecture Boundaries
  *Identity & Access Boundary:* Enforces least-privilege IAM/RBAC roles (Admin, App Service, and Developer) with strict token authentication and zero public write access.
  *Network Boundary:* Restricts public traffic to HTTPS ingress (Port 443) via a load balancer into isolated public and private subnets, protected by firewall/security group rules.
  *Storage & Data Boundary:* Isolates private object storage encrypted at rest (AES-256) and in transit (TLS 1.3), accessible exclusively to authorized compute identities.

# Repository Contents
   Architecturediagram.jpg — Visual cloud architecture diagram showing Identity, Network, and Storage boundaries
   Working_output.csv — Processed 24-row dataset including estimated_storage_cost_units
   validation-results.csv — Executed validation checks (T01–T03) and evidence
   README.docx — Full project documentation, assumptions, and limitations
   practice-data.csv, data-dictionary.csv, validation-template.csv — Untouched source input files
