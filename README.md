# Terraform Dependency Map

> Note: This project is vibe coded.

## Description

Terraform Dependency Map is a single-page visual app that helps you understand **resource creation order and dependencies** for Terraform infrastructure.

It currently supports Azure and AWS maps, and is designed for quick learning and planning before writing or reviewing Terraform code.

## Functionality

- Two-level map selection:
  - `Cloud Provider` dropdown (AWS, Azure), alphabetically sorted
  - `Resource Map` dropdown filtered by selected provider and alphabetically sorted
- Layered dependency visualization of each map (foundation to compute/advanced layers)
- Click any resource card to open a detail panel:
  - what the resource is
  - why it is required
  - what it depends on
- Dependency highlighting:
  - selecting a resource highlights related dependency nodes
  - hovering dependency tags highlights linked resources
- Provider-aware legend and auto-created resources section
- Terraform order panel showing typical resource application order
- Dark/Light theme toggle

## Available Maps

- `Azure - AKS Cluster` (`azure_aks`)
- `Azure - Virtual Machine` (`azure_vm`)
- `AWS - EC2 Instance` (`aws_ec2`)
- `AWS - VPC` (`aws_vpc`)

## Run Locally

No build step is required.

1. Open [`terraform-dependency-map.html`](/Users/shashankramakanth/Documents/GitHub/terraform-dependency-map/terraform-dependency-map.html) in a browser.
2. Ensure internet access is available (React and Babel are loaded via CDN).
3. Select a provider in `Cloud Provider`.
4. Select a map in `Resource Map`.

## Files

- [`terraform-dependency-map.html`](/Users/shashankramakanth/Documents/GitHub/terraform-dependency-map/terraform-dependency-map.html): app UI + map configs
- [`terraform-dependency-map-diagram.css`](/Users/shashankramakanth/Documents/GitHub/terraform-dependency-map/terraform-dependency-map-diagram.css): shared styles for controls and base theming
