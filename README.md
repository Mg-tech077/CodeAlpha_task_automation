# CodeAlpha_task_automation
Task automation with python scripts
import re

# Input and output file names
input_file = "input.txt"
output_file = "emails.txt"

# Read the contents of the input file
with open(input_file, "r") as file:
    text = file.read()

# Regular expression to find email addresses
email_pattern = r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}"

# Extract emails
emails = re.findall(email_pattern, text)

# Remove duplicates while preserving order
emails = list(dict.fromkeys(emails))

# Save emails to the output file
with open(output_file, "w") as file:
    for email in emails:
        file.write(email + "\n")

print(f"Found {len(emails)} email address(es).")
print(f"Saved to '{output_file}'.")
