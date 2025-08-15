# 🧠 JavaBuddyCLI Wiki
## Overview
JavaBuddyCLI is a Java desktop application designed to help users learn Java interactively. It explains Java terms, methods, and libraries with examples, making it a great companion for beginners and intermediate learners.

# 📦 Installation
## Compile and Package
javac JavaBuddyCLI.java
jar cfm JavaBuddyCLI.jar manifest.txt JavaBuddyCLI.class resources/

## Run the App
java -jar JavaBuddyCLI.jar

## Create a macOS DMG (Optional)
mkdir JavaBuddyDMG
cp JavaBuddyCLI.jar JavaBuddyDMG/
ln -s /Applications JavaBuddyDMG/Applications
hdiutil create -volname "JavaBuddyCLI" -srcfolder JavaBuddyDMG -ov -format UDZO JavaBuddyCLI.dmg


# 🧰 Features
Explains Java concepts with examples
Friendly GUI with custom icon
Lightweight and easy to use
Ideal for learners and educators
# 📁 Project Structure
JavaBuddyCLI/
├── JavaBuddyCLI.java
├── manifest.txt
├── resources/
│   └── icon_128x128.png
# 🧑‍💻 Contributing
Feel free to fork the repo, submit pull requests, or suggest features via issues. Contributions are welcome!

# 📄 License
This project is licensed under the MIT License.
