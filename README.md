## GAME_PROGRAM-EX--2

## EX:2 Create a player movement using character, collectable, player health and score

Name: SYED SHAMSHEER ALI
Reg No: 212225220114

##Aim
Create a playable third-person character in Unreal Engine that can move and run, collect coin-like collectibles, track a Score and Player Health, and display both on-screen (UI).

## Overview:


1. Player Character (BP_PlayerCharacter) — handles movement, input, health, and overlaps with collectables.
2. Collectable (BP_Collectable) — simple actor with collision that gives score (and optionally health) when overlapped.
3. UI (WBP_HUD) — UMG Widget showing Score and Health values.
4. GameMode / PlayerState — (optional) hold persistent Score/HighScore across respawns.
5. Game flow — pickup increments Score, maybe plays sound/particle and destroys the collectable; health decreases on damage, and player dies or respawns when health ≤ 0.

## Step-by-step Implementation (Blueprint-first)

1. Project & Input Setup:
* Create a Third Person Blueprint project (or use your existing ThirdPersonMap).
* Open Project Settings → Input and ensure these mappings exist:
* MoveForward (W / Up arrow) MoveRight (A/D or Left/Right) Turn / LookUp (mouse) Jump (SpaceBar) Run (Left Shift) — optional if you want sprint

2. Player Character Blueprint (BP_PlayerCharacter)
* Duplicate the existing ThirdPersonCharacter (or create a new Character blueprint) and name it BP_PlayerCharacter.
* Variables to add (Expose where useful):
* Score (Integer) — default 0 MaxHealth (Float) — e.g. 100.0 Health (Float) — default equal to MaxHealth bIsRunning (Boolean) — if you want sprinting Movement (in Event Graph):
* Use Add Movement Input hooked to MoveForward and MoveRight axis mappings. Use Turn and LookUp to rotate camera. If using Run: on Run Pressed set Max Walk Speed on the Character Movement component (e.g. 1200) and reset on Released (600 default). Health functions:
* Function: ApplyDamage(float DamageAmount)
* Subtract DamageAmount from Health. If Health <= 0 → call OnDeath event (disable input, play animation, respawn or show Game Over). Update HUD (call event to update widget binding). Function: AddHealth(float HealAmount)
* Add to Health but clamp to MaxHealth. Update HUD. Score management:
* Function: AddScore(int Amount)
* Score = Score + Amount → update HUD.
* BP_Collectable → OnComponentBeginOverlap (Sphere)
* Other Actor → Cast To BP_PlayerCharacter
* Branch (if cast success)
* Call AddScore(ScoreValue) on Player Character If GiveHealth > 0 Call AddHealth(GiveHealth) Play Sound at Location Spawn Emitter at Location Destroy Actor

BP_PlayerCharacter → AddScore (Custom Event):

Input: Amount (int) Score = Score + Amount Call UpdateScoreDisplay on the HUD widget reference (Optional) Play pickup sound, animate, or show floating text

BP_PlayerCharacter → ApplyDamage (Custom Event):

Input: Damage (float) Health = Health - Damage If Health <= 0 Call OnDeath (Disable Input; show Game Over) Update HUD: Call UpdateHealthDisplay

## Output:

<img width="516" height="215" alt="514219066-de7f675f-b056-4643-9cb2-6e8c2b604ecd" src="https://github.com/user-attachments/assets/5b3eae99-04f7-48a4-a6cd-7cb82bc35b11" />

<img width="1920" height="1200" alt="514219145-67e22272-7b7b-4ee5-92ea-7feda5adbde8" src="https://github.com/user-attachments/assets/c93f02e3-e67e-4e4c-8b7b-bc36ce142ec4" />

<img width="1920" height="1200" alt="514219228-af755341-4ff7-45fe-946a-046ee65609a5" src="https://github.com/user-attachments/assets/3bf9ba10-ed54-4372-9105-a699139f444e" />

<img width="1182" height="572" alt="514219523-7aa3d212-076e-43da-925b-0f59cf90208f" src="https://github.com/user-attachments/assets/b67408f9-5d91-4b74-83e8-cc9bd98a8586" />

## RESULT :

The AI character successfully roams within the defined NavMesh area, choosing random destinations at intervals using the Behavior Tree logic.
