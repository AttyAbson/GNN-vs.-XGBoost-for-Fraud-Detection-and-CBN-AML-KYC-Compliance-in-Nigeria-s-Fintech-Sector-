from nbconvert import PythonExporter
import nbformat

# Reload the uploaded file after code execution state reset
notebook_path = "/mnt/data/Code base.ipynb"

with open(notebook_path, "r", encoding="utf-8") as f:
    notebook_content = nbformat.read(f, as_version=4)

# Export notebook content to Python script for easier inspection
exporter = PythonExporter()
python_script, _ = exporter.from_notebook_node(notebook_content)

# Display the first part of the code to understand what it does
python_script[:1000]
