python
import os

# Define the path to save the script on the desktop
desktop_path = os.path.join(os.path.expanduser("~"), "Desktop", "script.py")

# Write the script content to a file
with open(desktop_path, 'w') as file:
    file.write("print('Hello, World!')")

# Function to push to GitHub (assuming you have a function defined for this)
def github_push(repo='name', file=desktop_path, content=None):
    # This is a placeholder for the actual GitHub push logic
    print(f"Pushing {file} to repository {repo}")

# Example usage of the function
github_push(repo='my-repo')
