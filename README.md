# Emergency Department: waiting room prototypes

Prototypes that make waiting in an emergency department (ED) clearer and less stressful.

**Start here:** https://sreepriyap.github.io/emergency-department/ (or scan `qr-emergency-department.png`). Nothing to install or log in to.

All patients, hospitals and data are fictional. The wait-time models were trained on synthetic data from a simulated hospital (Riverside General).

## How to use each prototype

### Tech solution: wait-time board and text updates

**Wait-time board** (`board-replay.html`) · best on a laptop or a phone turned sideways
The waiting-room screen, replaying a simulated Saturday (28 Nov 2026).
1. Press **Play**, or drag the time slider to any point in the day.
2. Pick a queue number and read its likely 30-minute window and the "Could be up to" time below it.
3. Tick **Show what really happened** to see when each person was actually seen.

**What-if board** (`board-concept.html`)
The same board, where you control what happens.
1. Press **Ambulance arrival (urgent)**, **Treatment space frees up** or **Clinician joins shift**.
2. Watch the waits move and the "Latest change" message explain why.
3. Press **Reset** to start again.

**Text update replay** (`sms-replay.html`) · best on a phone
Text threads from eight patients on the same day.
1. Choose a patient from the list (try **A-563 Luis**).
2. Press **Play** and watch texts arrive as tests are ordered, finish or run late.
3. Compare each step's first estimate with its latest one in the table.

**One wait-change text, up close** (`wait-change-text.html`)
A single update text in large type, with numbered notes on what each part says and why it was sent, and a timeline of what happened. Just read it.

**Choosing which texts to get** (`text-preferences.html`)
1. Tap **Reply 1**, **Reply 2** or **Reply 3** under the phone.
2. See which kinds of text stop and how many texts the patient would get.
3. Press **Start over** to try another option.

**Text message builder** (`sms-generator.html`) · staff view
1. Choose a patient, then what changed (for example, a scan running late).
2. Turn message options on or off and check the safety checks under the message.
3. Press **Send to phone preview** to see the text on a phone.

### Non-tech solution: volunteer program

**Volunteer simulator** (`volunteer.html`)
You are a patient in the waiting room and meet three kinds of volunteer: Service, Compassionate Care, and Accessibility and Language.
1. Choose a night and press **Play this night**.
2. Pick a reply at each step; your choices change how the wait goes.
3. Turn on **Show volunteer-scope notes** to see the rule behind each volunteer action.
4. At the end, compare what happened with what would have happened without a volunteer.

## Running it offline

Every page is a single self-contained file. Download the repository as a ZIP and open `index.html` in a browser.
