🌍 Ubuntu-Inspired Image Fetcher

“I am because we are” – The Wisdom of Ubuntu

This project is a Python program that embraces the Ubuntu philosophy of community, respect, and sharing.
It connects to the wider web community, respectfully fetches shared images, and organizes them neatly for later appreciation.

✨ Features

📥 Fetch images from the web using URLs

📂 Automatically creates a Fetched_Images/ directory

🖼️ Saves images with appropriate filenames (or generates one if missing)

🌐 Handles multiple URLs at once

🔒 Safety precautions when downloading files from unknown sources

Checks HTTP headers (Content-Type, Content-Length)

Accepts only valid image types

Skips overly large files (>5 MB)

♻️ Duplicate protection using file hashes (no repeated downloads)

🤝 Graceful error handling (HTTP errors, timeouts, broken links)

⚙️ Installation

Clone this repository:

git clone https://github.com/your-username/Ubuntu_Requests.git
cd Ubuntu_Requests


Install dependencies:

pip install requests

▶️ Usage

Run the script:

python ubuntu_image_fetcher.py


Enter one or multiple image URLs (separated by spaces):

Enter image URLs (separated by spaces): 
https://example.com/pic1.jpg https://example.com/pic2.png


✅ Images will be saved inside the Fetched_Images/ folder.

📖 Example Output
✅ Image saved: Fetched_Images/pic1.jpg
⚠️ Duplicate detected, skipping: pic2.png
⚠️ Skipped: https://example.com/file.txt (not an image, Content-Type=text/plain)
❌ Timeout while fetching https://slow-server.com/photo.png

🛡️ Ubuntu Principles in Action

Community → Connects to shared resources on the internet.

Respect → Handles errors politely without crashing.

Sharing → Organizes images for later appreciation.

Practicality → Useful, safe, and duplicate-free image fetching tool.

🧑‍💻 Evaluation Criteria

✅ Proper use of the requests library

✅ Effective error handling for network issues

✅ Appropriate file management and directory creation

✅ Clean, readable code with comments

✅ Faithfulness to Ubuntu principles

📜 License

This project is open-source under the MIT License.
Feel free to share, modify, and improve it in the spirit of Ubuntu!
