// note-organizer.ts
import * as fs from "fs";
import * as path from "path";

interface Note {
  title: string;
  tags: string[];
  content: string;
}

const NOTES_DIR = path.join(__dirname, "notes");

// Ensure notes folder exists
if (!fs.existsSync(NOTES_DIR)) {
  fs.mkdirSync(NOTES_DIR);
}

// Create a new note
function createNote(title: string, tags: string[], content: string): void {
  const safeTitle = title.replace(/\s+/g, "_").toLowerCase();
  const filePath = path.join(NOTES_DIR, `${safeTitle}.md`);

  const noteContent = `# ${title}\n\n**Tags:** ${tags.join(", ")}\n\n${content}`;
  fs.writeFileSync(filePath, noteContent, "utf-8");

  console.log(`✅ Note "${title}" created at ${filePath}`);
}

// Search notes by tag
function searchByTag(tag: string): void {
  const files = fs.readdirSync(NOTES_DIR);

  console.log(`🔎 Searching for notes with tag: "${tag}"\n`);

  files.forEach(file => {
    const content = fs.readFileSync(path.join(NOTES_DIR, file), "utf-8");
    if (content.includes(tag)) {
      console.log(`- ${file}`);
    }
  });
}

// Generate Table of Contents
function generateTOC(): void {
  const files = fs.readdirSync(NOTES_DIR);
  let toc = "# 📚 Notes Table of Contents\n\n";

  files.forEach(file => {
    const content = fs.readFileSync(path.join(NOTES_DIR, file), "utf-8");
    const firstLine = content.split("\n")[0]; // title line
    toc += `- [${firstLine.replace("# ", "")}](${file})\n`;
  });

  fs.writeFileSync(path.join(NOTES_DIR, "TOC.md"), toc, "utf-8");
  console.log("✅ TOC.md generated!");
}

// Example usage
createNote("My First Note", ["typescript", "learning"], "This is my first note!");
createNote("Project Ideas", ["ideas", "coding"], "Some cool project ideas go here.");
searchByTag("coding");
generateTOC();
