# Automate-AI-Second-Brain-LLM-Wiki-Pattern-With-Claude-Code-and-Obsidian

<img width="2752" height="1536" alt="AI_Daily_Operating_System_Blueprint" src="https://github.com/user-attachments/assets/4bd6226f-2be9-44ff-8c57-67e6233b6bc2" />

Build an AI second brain with Claude Code &amp; Obsidian. Automate daily briefings, backups &amp; calendar sync.

# Automate Your AI Second Brain

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-second-brain-claude-code-2)

---

![Image](http://learn.nextwork.org/radiant_blue_innocent_pawpaw/uploads/ai-second-brain-claude-code-2_h9f4k1z3)

---

## Introducing Today's Project!


In this project, I’m going to build a daily operating system inside my AI second brain using Claude Code and Obsidian. I’ll add version control with a private GitHub repo, set up MCP Connectors to tools like Google Calendar and Notion, and create two new slash commands: /briefing for a personalized morning overview and /debrief to capture each day’s progress. I’ll also automate a secret mission: scheduling /briefing as a cloud routine so it runs before I open my laptop every weekday.

### Key tools and concepts

In this step, I’m backing up my vault to a private GitHub repo and installing the Obsidian Git plugin for automatic sync every 10 minutes. This gives me version history and a cloud backup. Then I’m connecting at least one MCP connector—like Google Calendar—so Claude can read live data from my real world tools. Backups protect my second brain from data loss, while live connectors feed it up to date context from my calendar, tasks, or docs. Together, they power my daily operating system by keeping my AI informed and my vault safe, even if my laptop dies.

### Challenges and wins

In this project extension, I’m scheduling /briefing as a Cloud Routine so it runs every weekday morning on Anthropic’s infrastructure without me opening Claude Code. The routine commits the generated brief to wiki/log.md and syncs it to my GitHub vault before I even open my laptop. Moving /briefing from a manual command to an automated cloud routine turns my vault into a real operating system because the system works for me, not the other way around. I no longer have to remember to ask for a briefing. It’s just there when I start my day, ready with my calendar, priorities, and overnight updates.

---

## Setting Up My Vault

In this step, I’m setting up my environment so that Claude Code can connect to my Obsidian vault and external tools. I’ll install Claude Code and sign in. Then I’ll either bring my Part 1 vault or scaffold a fresh one with the CLAUDE.md file and the four slash commands: /ingest, /query, /lint, and /log. Finally, I’ll verify everything works by listing my slash commands, ensuring my second brain is ready for MCP Connectors and the new daily operating system.

![Image](http://learn.nextwork.org/radiant_blue_innocent_pawpaw/uploads/ai-second-brain-claude-code-2_r8v2n4m7)

### The four slash commands that carried over

The four slash commands I’m carrying into the rest of Part 2 are /ingest, /query, /lint, and /log. /ingest is for bringing external content like emails or transcripts into my vault. /query is for asking Claude questions based on my notes and wiki. /lint checks my vault for broken links or formatting issues. /log captures daily updates or progress entries. Together they form the foundation of my AI second brain, and now I’m ready to extend it with version control, MCP connectors, and the new daily briefing system.

![Image](http://learn.nextwork.org/radiant_blue_innocent_pawpaw/uploads/ai-second-brain-claude-code-2_t3q7w1y5)

---

## Backing Up and Connecting My Tools


I connected Google Calendar. Claude pulled my actual meetings for today, including titles, times, and links. It worked immediately after I signed in through the OAuth window and clicked Allow. Now my second brain can see my real time schedule, not just what I manually type into Obsidian. This live data will power my morning briefings, so Claude can tell me what’s ahead without me copying anything.


![Image](http://learn.nextwork.org/radiant_blue_innocent_pawpaw/uploads/ai-second-brain-claude-code-2_v7n4x8q2)

![Image](http://learn.nextwork.org/radiant_blue_innocent_pawpaw/uploads/ai-second-brain-claude-code-2_h5c1b6j9)

![Image](http://learn.nextwork.org/radiant_blue_innocent_pawpaw/uploads/ai-second-brain-claude-code-2_t2w8y5d4)

---

## Creating My Priorities Document


In this step, I’m creating a priorities.md file at my vault root with five sections: Projects, Areas, Resources, Archive, and Key People. Then I’m updating CLAUDE.md to reference it so Claude reads these priorities during every briefing and debrief. My AI assistant needs this document before it can generate useful briefings because without it, Claude sees everything in my vault as equally important. priorities.md acts like a steering wheel, separating what’s urgent (Projects) from what just needs monitoring (Areas) and what’s done (Archive). That way my morning brief highlights what actually matters to me this week, not just what’s noisy.

![Image](http://learn.nextwork.org/radiant_blue_innocent_pawpaw/uploads/ai-second-brain-claude-code-2_b7n5q1t3)

### Why specificity matters

My most specific priority is “Ship the v2 launch by Friday, including the updated onboarding flow and release notes.” Specificity matters because Claude’s briefings need concrete targets to filter noise from signal. If I say “work on the product,” Claude cannot distinguish between a critical deadline and a nice to have background task. But a clear deliverable with a date lets Claude prioritize calendar blocks, surface related emails, and flag anything blocking that specific outcome. Without specifics, my morning briefing becomes a generic dump of everything, not a focused plan for what actually moves forward today.

---

## Building and Running the Daily Loop

In this step, I’m building the /briefing and /debrief slash commands, then running the full morning to evening loop. The full loop matters because building each command in isolation doesn’t prove they work together. A morning briefing might be great, but if the evening debrief fails to capture what actually happened, my wiki stays incomplete. Running the whole end to end flow forces my priorities, connectors, and ingest pipeline to work as one system. It turns isolated pieces into a daily habit that actually keeps my second brain synchronized with my real life.

![Image](http://learn.nextwork.org/radiant_blue_innocent_pawpaw/uploads/ai-second-brain-claude-code-2_p3w8r6t2)

### Interactive mode versus quick mode

I’d use quick mode when my day was straightforward and I just need to log a summary without reflection, like shipping a clear task or finishing a known project. Interactive mode is better for messy or complex days when priorities shifted, blockers appeared, or new ideas surfaced. That’s when the conversation helps me extract signal from noise. A smooth execution day calls for quick mode. A day where I feel scattered or learned something unexpected calls for interactive mode so my debrief captures what actually mattered, not just what got done.

![Image](http://learn.nextwork.org/radiant_blue_innocent_pawpaw/uploads/ai-second-brain-claude-code-2_t5v9b4j7)

---

## Automating the Briefing with a Cloud Routine


In this project extension, my morning habit will be opening Obsidian with my coffee and reading the latest entry in wiki/log.md before checking email or Slack. That forces my brain to orient on what matters, not what’s loudest. If the briefing ever misses the mark, I’d tune it by editing priorities.md to be more specific about current projects and key people. I’d also adjust the /briefing command to pull different connectors or change how it summarizes my calendar. The system is a feedback loop: a bad briefing means my inputs are vague, not that automation failed.

![Image](http://learn.nextwork.org/radiant_blue_innocent_pawpaw/uploads/ai-second-brain-claude-code-2_w9p3n6j1)

![Image](http://learn.nextwork.org/radiant_blue_innocent_pawpaw/uploads/ai-second-brain-claude-code-2_q5v2b7h4)

---

## Shrinking My Briefing's Token Footprint

### Trimming the tool surface with allowed-tools

### Delegating heavy reads to a subagent

---

## Wrapping Up

### Key tools and concepts I learnt

The key tools I used include Claude Code Desktop, Obsidian with the Obsidian Git plugin, a private GitHub repository for version control, MCP Connectors (specifically Google Calendar), slash commands like /pull-sources, /briefing, /debrief, and Cloud Routines for automation. Key concepts I learned include separating read only connectors from auto ingest via /pull-sources, using priorities.md as a steering wheel instead of letting Claude treat all data equally, distilling debriefs into 3 5 bullets of signal not transcript, and scheduling routines on Anthropic’s cloud so my briefing runs even when my laptop is off.

### How long this project took me

This project took me approximately 1 hour spread across two evenings for both projects. The most challenging part was tuning the /pull-sources filters to avoid grabbing too much noise from Gmail and calendar notifications. I had to adjust volume caps and exclude rules a few times before the raw folder stopped filling with low signal items. Once that was dialed in, the rest flowed smoothly, especially the Cloud Routine setup which worked on the first try. The steepest learning curve was trusting that a well structured priorities.md matters more than adding more connectors.

### Why I did this project

I did this project today to learn how to turn my messy notes and scattered tools into a daily operating system that runs itself. I wanted my AI second brain to do more than just store information, I wanted it to actively brief me each morning and capture what matters each evening without me remembering to flip the switch. Another skill I want to learn is how to build custom MCP connectors for tools that aren’t officially supported yet, like my CRM and personal task manager. I also want to get better at writing slash commands that chain together, so one command can trigger a whole workflow.

---

---
