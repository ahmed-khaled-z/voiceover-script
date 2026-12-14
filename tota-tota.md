# Tota Tota — facts for scripts

- **What it is:** a website where parents create a personalised children's storybook with their own child as the hero. Parent picks a story, uploads the child's photo, the child appears inside the illustrations, and the printed book is delivered home.
- **Name / domain:** توتا توتا — `tota-tota.com`, spoken `توتا توتا دوت كوم`.
- **Ages:** stories are for 3–8 (the audience default of 3–10 is for parents).
- **Current books** (real covers exist for all): يوسف في وادي الديناصورات، يحيى وأسرار الفضاء السحري، فريدة ورحلتها إلى العدالة، زين بطل مضمار السباق، معادلة البطل: قصة نوح، آسيا الأميرة المفقودة في أتلانتس، رقية وفرشاة الأحلام. Check the live list through the admin MCP (`books_list`) before naming one; titles change.
- **Price:** do not state one unless the user gives it; the catalogue has compare-at prices that may not be a live offer.
- **Brand look for visual notes:** violet `#685bc6`, magenta `#e705a3`, gold accents, cream background; flat playful doodles (stars, squiggles, confetti) like the print flyer. Real product imagery only (covers, logo, site "how it works" images); no AI-generated scenes.
- **Video pipeline:** the recorded audio goes to the `motion-graphics-video` skill, which builds the video in `~/projects/iamahero-promo` (reference build for `hero-ad`: composition `TotaAd` in `src/ad/`; for `kinetic`: the skill's `templates/kinetic/`). Visual notes are its storyboard, and each flagged word becomes a beat.
- **Kinetic style assets:** real kids' photos cut out as stickers (site `dreams/child.jpg` and its hero versions, `hero/` girl photo and astronaut), real covers as cards. Never a customer's child without the parent's written OK.
