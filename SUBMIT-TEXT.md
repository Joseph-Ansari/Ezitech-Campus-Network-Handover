# Text for the portal (Task 5)

## What you did (60+ characters)
I built the handover package for the campus network: /configs with the router and switch configs, /outputs with the ping, DHCP, routing and trunk outputs, and /docs with the IP plan, deployment steps and a 5-step test checklist, plus a README and link.txt. The hardest part was collecting a running-config from every device so the files match what is running. This delivers all five planned tasks; ACLs between VLANs and a second router were not part of the plan and are listed as future improvements.

## Supervisor question: where are /configs, /outputs and /docs with .txt files, and why built that way?
They are the three top-level folders of the repo: configs/ has each device's running-config as a .txt, outputs/ has the show and test outputs as .txt, and docs/ has the IP/VLAN plan, deployment steps and checklist as .txt. I separated them so one IT person can find what to restore (configs), what proves it works (outputs) and how to rebuild and test it (docs) without asking us.
