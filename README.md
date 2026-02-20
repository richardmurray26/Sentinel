KQL Batch Reader Notes:

This version of the Bulk Loader is much smarter. It reads the first few lines of your .kql files to find "Metadata Tags" (e.g., // Severity: High). This means you don't have to change the script every time you add a new detection; you just tag the script itself.
1. How to Tag your .KQL Files
Add these comments to the very top of each modernized .kql file in your folder:
kql
// Name: Global Admin Login Alert
// Severity: High
// Tactics: Persistence, PrivilegeEscalation
// Frequency: 15m

let start = ... (your KQL code here)
