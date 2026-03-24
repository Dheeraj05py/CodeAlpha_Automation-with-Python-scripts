# CodeAlpha_Automation-with-Python-scripts
this code is designed to extract all email.
To move all jpg files to new folder 
import os
import shutil

source_folder = "source_folder_path"
destination_folder = "destination_folder_path"

# Create destination folder if it doesn't exist
os.makedirs(destination_folder, exist_ok=True)

for file in os.listdir(source_folder):
    if file.endswith(".jpg"):
        src = os.path.join(source_folder, file)
        dest = os.path.join(destination_folder, file)
        shutil.move(src, dest)

print("All .jpg files moved successfully!")
To extract all Email address from a txt file
import re

with open("input.txt", "r") as file:
    content = file.read()

emails = re.findall(r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}", content)

with open("emails.txt", "w") as file:
    for email in emails:
        file.write(email + "\n")

print("Emails extracted successfully!")
Scrape webpage title and save it
import requests
from bs4 import BeautifulSoup

url = "https://example.com"

response = requests.get(url)
soup = BeautifulSoup(response.text, "html.parser")

title = soup.title.string

with open("title.txt", "w") as file:
    file.write(title)

print("Title saved successfully!")[text.py](https://github.com/user-attachments/files/26201599/text.py)
[scrape.py](https://github.com/user-attachments/files/26201598/scrape.py)
[Autonation CodeAlpha.py](https://github.com/user-attachments/files/26201597/Autonation.CodeAlpha.py)
