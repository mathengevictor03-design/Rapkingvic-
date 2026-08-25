# Rapkingvic-
// Beat information const beat = {   name: "My First Beat",   file: "/my-first-beat.mp3",   producer: "Rapkingvic", };  // Play the beat function playBeat() {   const audio = new Audio(beat.file);   audio.play(); }  // Download the beat function downloadBeat() {   const link = document.createElement("a");   link.href = beat.file;   link.download 
