# n8n Workflow — T-Shirt Update & Inventory Automation
# Overview

This workflow automates the process of handling T-shirt requests submitted through a Google Form, updating the inventory, and sending a summary email with the results.

# Workflow Description

The process connects to Google Sheets, filters new form submissions, reduces available stock, updates inventory records, and finally sends an email notification summarizing the updates.

# Main Steps

# Trigger:

The workflow starts either when a new row is added to the Google Sheet (via the Google Sheets Trigger) or through a scheduled trigger.

# Read and Filter Requests (Google Sheets):

Reads the “T-shirt Requests” sheet.

Filters out incomplete entries or requests without an email address.

# Inventory Filtering:

Groups valid requests.

Retrieves current inventory data from another Google Sheet.

Matches requested items with available stock.

# Reduce Inventory:

Calculates the new stock levels by subtracting the requested quantities.

# Update Sheets:

Updates both the Orders Sheet with confirmation statuses and the Inventory Sheet with adjusted quantities.

# Merge and Summarize:

Combines data from both updates into a single summary.

Prepares the information for email delivery.

# Send Email Notification:

Sends a summary email via Gmail, confirming that the update process has finished successfully.

# Example message:

“The T-shirt update process has been completed successfully.
Thank you for your attention.”

Tools Used

Google Sheets → for reading and updating data.

Gmail → for sending email notifications.

n8n Core Nodes → filtering, merging, and formatting data.

# Result

# At the end of the workflow:

The Google Sheets data is synchronized and up to date.

The inventory reflects the reduced quantities.

A notification email is automatically sent summarizing the operation.
