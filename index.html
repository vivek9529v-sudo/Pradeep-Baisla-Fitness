<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pradeep Baisla Fitness</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js" onerror="var s=document.createElement('script');s.src='https://unpkg.com/three@0.128.0/examples/js/loaders/GLTFLoader.js';document.head.appendChild(s);"></script>
  <style>
    body { font-family: 'Inter', sans-serif; background: #07090d; color: #f8fafc; overflow-x: hidden; }
    .font-display { font-family: 'Space Grotesk', sans-serif; }
    .bg-bg { background-color: #07090d; }
    .bg-surface2 { background-color: #151b26; }
    .border-line { border-color: #232c3d; }
    .text-muted { color: #94a3b8; }
    .text-lime { color: #8ef01e; }
    .bg-lime { background-color: #8ef01e; }
    .text-cyan { color: #38bdf8; }
    .bg-cyan { background-color: #38bdf8; }
    .tile-3d {
      background: linear-gradient(180deg, #161d2a 0%, #0f141e 100%);
      border: 1px solid #232c3d;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.06);
    }
    .hero-glow {
      background:
        radial-gradient(circle at 82% 18%, rgba(142, 240, 30, 0.16), transparent 45%),
        radial-gradient(circle at 15% 85%, rgba(56, 189, 248, 0.14), transparent 45%),
        linear-gradient(180deg, #151c29 0%, #0b0f17 100%);
    }
    .photo-box {
      background: radial-gradient(circle at top, #ffffff 0%, #e2e8f0 100%);
    }
    .brand-logo-mark {
      background: linear-gradient(155deg, #1b2434 0%, #0d121c 100%);
      border: 1px solid rgba(142, 240, 30, 0.35);
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.14);
    }
  </style>
  <script>
    window.__handleExImgError = function (img) {
      if (!img) return;
      const list = (img.dataset.fallbacks || '').split('|').filter(Boolean);
      let idx = Number(img.dataset.try || '0') + 1;
      while (idx < list.length && list[idx] === img.src) idx++;
      if (idx < list.length) {
        img.dataset.try = String(idx);
        img.src = list[idx];
        return;
      }
      img.classList.add('hidden');
      const parent = img.parentElement;
      const fallback = parent ? parent.querySelector('.img-svg-fallback') : null;
      if (fallback) fallback.classList.remove('hidden');
    };

    const BASE = 'https://raw.githubusercontent.com/yuhonas/free-exercise-db/main/exercises/';
    const PHOTO_CDNS = [
      'https://cdn.jsdelivr.net/gh/yuhonas/free-exercise-db@main/exercises/',
      'https://raw.githubusercontent.com/yuhonas/free-exercise-db/main/exercises/'
    ];
    const FOLDER_ALIASES = {
      Cable_Crossover: ['Cable_Crossover', 'Cable_Iron_Cross', 'Seated_Cable_Rows'],
      Low_Cable_Crossover: ['Low_Cable_Crossover', 'Cable_Crossover', 'Incline_Dumbbell_Press'],
      Seated_Cable_Rows: ['Seated_Cable_Rows', 'One-Arm_Dumbbell_Row', 'Bent_Over_Barbell_Row'],
      'Straight-Arm_Pulldown': ['Straight-Arm_Pulldown', 'Wide-Grip_Lat_Pulldown', 'Cable_Crossover'],
      Reverse_Machine_Flyes: ['Reverse_Machine_Flyes', 'Seated_Bent-Over_Rear_Delt_Raise', 'Face_Pull'],
      Cable_Lateral_Raise: ['Cable_Lateral_Raise', 'Side_Lateral_Raise', 'Dumbbell_Shoulder_Press'],
      'Cable_Hammer_Curls_-_Rope_Attachment': ['Cable_Hammer_Curls_-_Rope_Attachment', 'Cable_Curl', 'Alternate_Hammer_Curl'],
      Cable_Rope_Overhead_Triceps_Extension: ['Cable_Rope_Overhead_Triceps_Extension', 'Seated_Triceps_Press', 'Triceps_Pushdown_-_Rope_Attachment'],
      'Seated_Dumbbell_Palms-Up_Wrist_Curl': ['Seated_Dumbbell_Palms-Up_Wrist_Curl', 'Seated_Barbell_Wrist_Curl', 'Reverse_Barbell_Curl'],
      'Seated_Dumbbell_Palms-Down_Wrist_Curl': ['Seated_Dumbbell_Palms-Down_Wrist_Curl', 'Reverse_Barbell_Curl', 'Seated_Barbell_Wrist_Curl'],
      Seated_Barbell_Wrist_Curl: ['Seated_Barbell_Wrist_Curl', 'Seated_Dumbbell_Palms-Up_Wrist_Curl', 'Barbell_Curl'],
      Reverse_Cable_Curl: ['Reverse_Cable_Curl', 'Reverse_Barbell_Curl', 'Cable_Curl'],
      Cable_Pull_Through: ['Cable_Pull_Through', 'Stiff-Legged_Dumbbell_Deadlift', 'Barbell_Deadlift'],
      Kneeling_Hip_Extension: ['Kneeling_Hip_Extension', 'Barbell_Hip_Thrust', 'Stiff-Legged_Dumbbell_Deadlift'],
      Cable_Woodchoppers: ['Cable_Woodchoppers', 'Cable_Crunch', 'Dumbbell_Side_Bends'],
      Arm_Circles: ['Arm_Circles', 'Side_Lateral_Raise', 'Pushups'],
      Seated_Hamstring_Stretch: ['Seated_Hamstring_Stretch', 'Bodyweight_Squat', 'Plank']
    };
    const GROUPS = ['All', 'Chest', 'Back', 'Shoulders', 'Biceps', 'Triceps', 'Forearms', 'Legs', 'Glutes', 'Core'];
    const EQUIPMENTS = ['All', 'Barbell', 'Dumbbell', 'Cable', 'Bodyweight'];
    const EXERCISES = [
      // Chest (Barbell, Dumbbell, Cable, Bodyweight)
      { id: '1', name: 'Incline Dumbbell Press', group: 'Chest', equip: 'Dumbbell', side: 'front', sets: '3–4 × 8–12', folder: 'Incline_Dumbbell_Press', yt: '8fXfwG4ftaQ', cue: 'Set bench to 30°, tuck elbows slightly, and lower to a deep chest stretch.' },
      { id: '2', name: 'Flat Barbell Bench Press', group: 'Chest', equip: 'Barbell', side: 'front', sets: '3–4 × 6–10', folder: 'Barbell_Bench_Press_-_Medium_Grip', yt: 'sRuKSZLcmWM', cue: 'Plant feet, brace upper back, and press smoothly over mid-chest.' },
      { id: '13', name: 'Cable Chest Fly', group: 'Chest', equip: 'Cable', side: 'front', sets: '3 × 12–15', folder: 'Cable_Crossover', yt: 'taI4XduLpTk', cue: 'Keep a soft bend in elbows and bring hands together in a wide hug.' },
      { id: '14', name: 'Weighted Dips (Chest)', group: 'Chest', equip: 'Bodyweight', side: 'front', sets: '3 × 8–12', folder: 'Dips_-_Chest_Version', yt: '2z8JmcrW-As', cue: 'Lean torso slightly forward and lower until upper arms reach parallel.' },
      { id: '15', name: 'Push-Ups (Tempo)', group: 'Chest', equip: 'Bodyweight', side: 'front', sets: '3 × 12–20', folder: 'Pushups', yt: 'IODxDxX7oi4', cue: 'Keep glutes and core braced; touch chest lightly with controlled descent.' },
      { id: '41', name: 'Incline Barbell Bench Press', group: 'Chest', equip: 'Barbell', side: 'front', sets: '3–4 × 6–10', folder: 'Barbell_Incline_Bench_Press_-_Medium_Grip', yt: 'SrqOu55lrYU', cue: 'Lower bar to upper chest with controlled tempo and drive up cleanly.' },
      { id: '42', name: 'Flat Dumbbell Press', group: 'Chest', equip: 'Dumbbell', side: 'front', sets: '3–4 × 8–12', folder: 'Dumbbell_Bench_Press', yt: 'VmB1G1K7v94', cue: 'Allow a deeper stretch at the bottom than a barbell permits.' },
      { id: '43', name: 'Low-to-High Cable Fly', group: 'Chest', equip: 'Cable', side: 'front', sets: '3 × 12–15', folder: 'Low_Cable_Crossover', yt: 'Iwe6AmxVf7o', cue: 'Sweep cables upward to collarbone level to emphasize upper pec fibers.' },

      // Back (Barbell, Dumbbell, Cable, Bodyweight)
      { id: '3', name: 'Neutral Lat Pulldown', group: 'Back', equip: 'Cable', side: 'back', sets: '3–4 × 8–12', folder: 'Wide-Grip_Lat_Pulldown', yt: 'n9-LFZWeqZ4', cue: 'Drive elbows toward hips and pause at the bottom without leaning back.' },
      { id: '4', name: 'Chest-Supported Row', group: 'Back', equip: 'Cable', side: 'back', sets: '3–4 × 8–12', folder: 'Seated_Cable_Rows', yt: '2ByilQ4NaAs', cue: 'Keep chest braced on the pad and squeeze shoulder blades together.' },
      { id: '16', name: 'Single-Arm Dumbbell Row', group: 'Back', equip: 'Dumbbell', side: 'back', sets: '3 × 10–12 / side', folder: 'One-Arm_Dumbbell_Row', yt: 'pYcpY20QaE8', cue: 'Pull the dumbbell toward your hip pocket, not straight up to the chest.' },
      { id: '17', name: 'Pull-Ups / Assisted Pull-Ups', group: 'Back', equip: 'Bodyweight', side: 'back', sets: '3–4 × 6–12', folder: 'Pullups', yt: 'eGo4IYlbE5g', cue: 'Initiate with scapular depression and clear the chin smoothly.' },
      { id: '18', name: 'Straight-Arm Cable Pulldown', group: 'Back', equip: 'Cable', side: 'back', sets: '3 × 12–15', folder: 'Straight-Arm_Pulldown', yt: 'AjCCz99oo7Q', cue: 'Hinge slightly at the hips and sweep the bar to your thighs using lats.' },
      { id: '44', name: 'Barbell Bent-Over Row', group: 'Back', equip: 'Barbell', side: 'back', sets: '3–4 × 6–10', folder: 'Bent_Over_Barbell_Row', yt: 'FWJR5Ve8bnQ', cue: 'Brace core, keep back flat, and pull bar into lower abdomen.' },
      { id: '45', name: 'Dumbbell Pullover (Back)', group: 'Back', equip: 'Dumbbell', side: 'back', sets: '3 × 12–15', folder: 'Bent-Arm_Dumbbell_Pullover', yt: 'FK4r8mruFGI', cue: 'Lower dumbbell behind head with slight elbow bend for a lat stretch.' },

      // Shoulders (Barbell, Dumbbell, Cable)
      { id: '5', name: 'Dumbbell Lateral Raise', group: 'Shoulders', equip: 'Dumbbell', side: 'front', sets: '4 × 12–16', folder: 'Side_Lateral_Raise', yt: 'Kl3LEzQ5Zqs', cue: 'Lead with elbows slightly forward in the scapular plane.' },
      { id: '6', name: 'Seated Dumbbell Press', group: 'Shoulders', equip: 'Dumbbell', side: 'front', sets: '3–4 × 8–10', folder: 'Dumbbell_Shoulder_Press', yt: 'k6tzKisR3NY', cue: 'Keep ribs stacked over pelvis and press to smooth lockout.' },
      { id: '19', name: 'Cable Face Pull', group: 'Shoulders', equip: 'Cable', side: 'back', sets: '3–4 × 15–20', folder: 'Face_Pull', yt: 'rep-qVOkqgk', cue: 'Pull rope toward forehead and externally rotate thumbs back.' },
      { id: '20', name: 'Reverse Pec Deck Fly', group: 'Shoulders', equip: 'Cable', side: 'back', sets: '3 × 12–15', folder: 'Reverse_Machine_Flyes', yt: '5YK4bgzXDp0', cue: 'Sweep arms out wide to isolate posterior deltoids without shrugging.' },
      { id: '21', name: 'Cable Lateral Raise', group: 'Shoulders', equip: 'Cable', side: 'front', sets: '3 × 12–16 / side', folder: 'Cable_Lateral_Raise', yt: 'PPrz7fNjktY', cue: 'Maintain constant cable tension at the bottom and raise to shoulder height.' },
      { id: '46', name: 'Standing Barbell Overhead Press', group: 'Shoulders', equip: 'Barbell', side: 'front', sets: '3–4 × 6–10', folder: 'Standing_Military_Press', yt: '2yjwXTZQDDI', cue: 'Squeeze glutes, move head back slightly for bar path, lock out overhead.' },
      { id: '47', name: 'Barbell Upright Row', group: 'Shoulders', equip: 'Barbell', side: 'front', sets: '3 × 10–12', folder: 'Upright_Barbell_Row', yt: 'um3VVzqunBU', cue: 'Use a wide grip and stop at mid-chest to protect shoulder joints.' },
      { id: '48', name: 'Cable Rear Delt Fly', group: 'Shoulders', equip: 'Cable', side: 'back', sets: '3 × 15–20', folder: 'Seated_Bent-Over_Rear_Delt_Raise', yt: 'EA7u4Q_8HQ0', cue: 'Cross cables or pull single handles back horizontally for rear delts.' },

      // Biceps (Barbell, Dumbbell, Cable)
      { id: '7', name: 'Incline Dumbbell Curl', group: 'Biceps', equip: 'Dumbbell', side: 'front', sets: '3 × 10–12', folder: 'Incline_Dumbbell_Curl', yt: '8WJX5B6oR4E', cue: 'Pin elbows behind torso for a full long-head stretch.' },
      { id: '22', name: 'EZ-Bar Preacher Curl', group: 'Biceps', equip: 'Barbell', side: 'front', sets: '3 × 10–12', folder: 'Preacher_Curl', yt: 'fIWP-FRFNU0', cue: 'Keep armpits snug on the pad and stop just shy of full elbow lock.' },
      { id: '23', name: 'Hammer Dumbbell Curl', group: 'Biceps', equip: 'Dumbbell', side: 'front', sets: '3 × 10–14', folder: 'Alternate_Hammer_Curl', yt: 'zC3nLlEvin4', cue: 'Neutral grip targets brachialis and adds thickness to the upper arm.' },
      { id: '24', name: 'Cable Bayesian / Behind-Back Curl', group: 'Biceps', equip: 'Cable', side: 'front', sets: '3 × 12–15', folder: 'Cable_Curl', yt: 'NFzTWp2qpiE', cue: 'Step forward for deep stretch under load and curl without moving shoulders.' },
      { id: '49', name: 'Barbell Biceps Curl', group: 'Biceps', equip: 'Barbell', side: 'front', sets: '3 × 8–12', folder: 'Barbell_Curl', yt: 'kwG2ipFRgfo', cue: 'Keep elbows tucked at sides with zero torso swing.' },
      { id: '50', name: 'Cable Rope Hammer Curl', group: 'Biceps', equip: 'Cable', side: 'front', sets: '3 × 12–15', folder: 'Cable_Hammer_Curls_-_Rope_Attachment', yt: 'vszt3Qp-iIY', cue: 'Curl with neutral palms and squeeze peak at the top.' },

      // Triceps (Barbell, Dumbbell, Cable)
      { id: '8', name: 'Overhead Rope Extension', group: 'Triceps', equip: 'Cable', side: 'back', sets: '3–4 × 10–14', folder: 'Cable_Rope_Overhead_Triceps_Extension', yt: 'NTk0Igxqcsk', cue: 'Keep upper arms steady beside ears and lock out cleanly.' },
      { id: '25', name: 'Triceps Rope Pushdown', group: 'Triceps', equip: 'Cable', side: 'back', sets: '3–4 × 12–15', folder: 'Triceps_Pushdown_-_Rope_Attachment', yt: 'vB5OHsJ3EME', cue: 'Flare rope ends gently at lockout while keeping elbows pinned.' },
      { id: '26', name: 'Skullcrushers (EZ-Bar)', group: 'Triceps', equip: 'Barbell', side: 'back', sets: '3 × 8–12', folder: 'Lying_Close-Grip_Barbell_Triceps_Extension_Behind_The_Head', yt: 'd_KZxkY_0cM', cue: 'Lower bar slightly behind the crown of the head for long-head stretch.' },
      { id: '27', name: 'Close-Grip Bench Press', group: 'Triceps', equip: 'Barbell', side: 'front', sets: '3 × 8–10', folder: 'Close-Grip_Barbell_Bench_Press', yt: 'nEF0bv2XyHO', cue: 'Hands shoulder-width; keep elbows tucked to drive triceps lockout.' },
      { id: '51', name: 'Dumbbell Overhead Triceps Extension', group: 'Triceps', equip: 'Dumbbell', side: 'back', sets: '3 × 10–14', folder: 'Seated_Triceps_Press', yt: 'YbX7Wd8jQ-Q', cue: 'Lower dumbbell smoothly behind head and extend without flaring ribs.' },
      { id: '52', name: 'Dumbbell Kickback', group: 'Triceps', equip: 'Dumbbell', side: 'back', sets: '3 × 12–15 / arm', folder: 'Tricep_Dumbbell_Kickback', yt: '6SS6K3lAwZ8', cue: 'Lock upper arm parallel to floor and pause at full extension.' },

      // Forearms (Barbell, Dumbbell, Cable)
      { id: '9', name: 'Reverse Barbell Curl', group: 'Forearms', equip: 'Barbell', side: 'front', sets: '3 × 12–15', folder: 'Reverse_Barbell_Curl', yt: 'yz2eCSWoY4E', cue: 'Control the wrist and brachioradialis without swinging.' },
      { id: '28', name: 'Seated Dumbbell Wrist Curl', group: 'Forearms', equip: 'Dumbbell', side: 'front', sets: '3 × 15–20', folder: 'Seated_Dumbbell_Palms-Up_Wrist_Curl', yt: 'M8TpHw5aYgA', cue: 'Rest forearms on thighs and let fingers roll out before curling up.' },
      { id: '29', name: 'Wrist Extension Curl', group: 'Forearms', equip: 'Dumbbell', side: 'front', sets: '3 × 15–20', folder: 'Seated_Dumbbell_Palms-Down_Wrist_Curl', yt: 'xENVg7RX_O8', cue: 'Palms down; lift back of hands smoothly to train extensor muscles.' },
      { id: '30', name: 'Farmer’s Walk Carry', group: 'Forearms', equip: 'Dumbbell', side: 'front', sets: '3 × 40–60 sec', folder: 'Farmers_Walk', yt: '1uOs1hP3u4A', cue: 'Crush handles, pack shoulders down, and walk with tall posture.' },
      { id: '53', name: 'Barbell Wrist Curl', group: 'Forearms', equip: 'Barbell', side: 'front', sets: '3 × 15–20', folder: 'Seated_Barbell_Wrist_Curl', yt: '7J8v5f1o4R8', cue: 'Roll bar to fingertips and curl tightly with forearms anchored.' },
      { id: '54', name: 'Cable Reverse Curl', group: 'Forearms', equip: 'Cable', side: 'front', sets: '3 × 12–15', folder: 'Reverse_Cable_Curl', yt: '5V9w4p4E2mI', cue: 'Pronated grip keeps constant cable tension on brachioradialis.' },

      // Legs (Barbell, Dumbbell, Cable)
      { id: '10', name: 'Barbell Back Squat', group: 'Legs', equip: 'Barbell', side: 'front', sets: '3–4 × 6–10', folder: 'Barbell_Full_Squat', yt: 'dW3zj79xfrc', cue: 'Brace core, track knees over toes, and drive through mid-foot.' },
      { id: '31', name: '45° Leg Press', group: 'Legs', equip: 'Barbell', side: 'front', sets: '3–4 × 10–15', folder: 'Leg_Press', yt: 'BnacvXdaxq8', cue: 'Keep lower back glued to the pad and avoid locking knees hard.' },
      { id: '32', name: 'Machine Leg Extension', group: 'Legs', equip: 'Cable', side: 'front', sets: '3 × 12–15', folder: 'Leg_Extensions', yt: 'uM86QE59Tgc', cue: 'Pause 1 second at full quad contraction and lower slowly.' },
      { id: '33', name: 'Seated Leg Curl', group: 'Legs', equip: 'Cable', side: 'back', sets: '3 × 10–15', folder: 'Seated_Leg_Curl', yt: 'xdbEG3xGLI8', cue: 'Align knee axis with pivot pad and curl heels under the seat.' },
      { id: '34', name: 'Standing Calf Raise', group: 'Legs', equip: 'Dumbbell', side: 'back', sets: '4 × 12–16', folder: 'Standing_Calf_Raises', yt: 'pHm6LFuGGbs', cue: 'Deep Achilles stretch at bottom; full peak pause at top.' },
      { id: '55', name: 'Goblet Dumbbell Squat', group: 'Legs', equip: 'Dumbbell', side: 'front', sets: '3 × 10–15', folder: 'Goblet_Squat', yt: 'MeIiIdhvXT4', cue: 'Hold dumbbell at chest, sit upright between hips, stay tall.' },
      { id: '56', name: 'Cable Pull-Through (Hamstrings)', group: 'Legs', equip: 'Cable', side: 'back', sets: '3 × 12–15', folder: 'Cable_Pull_Through', yt: '9C4e3Q3jF2I', cue: 'Hinge back with straight arms and snap hips forward.' },

      // Glutes (Barbell, Dumbbell, Cable)
      { id: '11', name: 'Romanian Deadlift', group: 'Glutes', equip: 'Barbell', side: 'back', sets: '3–4 × 8–10', folder: 'Barbell_Deadlift', yt: '_TchJLlBO-4', cue: 'Push hips straight back with soft knees until hamstrings stretch.' },
      { id: '35', name: 'Barbell Hip Thrust', group: 'Glutes', equip: 'Barbell', side: 'front', sets: '3–4 × 8–12', folder: 'Barbell_Hip_Thrust', yt: 'SEyxJ30-yGo', cue: 'Tuck chin slightly, drive through heels, and lock out glutes.' },
      { id: '36', name: 'Bulgarian Split Squat', group: 'Glutes', equip: 'Dumbbell', side: 'back', sets: '3 × 8–12 / leg', folder: 'Single_Leg_Leg_Press', yt: '2C-yuAuPKPF', cue: 'Slight forward torso lean emphasizes glutes and rear hip stretch.' },
      { id: '37', name: 'Dumbbell Sumo Squat', group: 'Glutes', equip: 'Dumbbell', side: 'front', sets: '3 × 12–15', folder: 'Dumbbell_Sumo_Squat', yt: 'sQ-lwJtpwUc', cue: 'Wide stance with toes turned out to target inner thighs and glutes.' },
      { id: '57', name: 'Cable Glute Kickback', group: 'Glutes', equip: 'Cable', side: 'back', sets: '3 × 12–15 / leg', folder: 'Kneeling_Hip_Extension', yt: 'sqNwDk6z1YQ', cue: 'Keep pelvis square and extend hip without arching lower back.' },
      { id: '58', name: 'Dumbbell RDL', group: 'Glutes', equip: 'Dumbbell', side: 'back', sets: '3 × 10–12', folder: 'Stiff-Legged_Dumbbell_Deadlift', yt: '1uDiW5--rAE', cue: 'Slide dumbbells along thighs and stop once hamstrings tighten.' },

      // Core (Barbell, Dumbbell, Cable, Bodyweight)
      { id: '12', name: 'Kneeling Cable Crunch', group: 'Core', equip: 'Cable', side: 'front', sets: '3–4 × 12–15', folder: 'Cable_Crunch', yt: 'hph0qDyyk2I', cue: 'Round the spine to flex the abs—avoid sitting back onto heels.' },
      { id: '38', name: 'Hanging Leg Raise', group: 'Core', equip: 'Bodyweight', side: 'front', sets: '3 × 10–15', folder: 'Hanging_Leg_Raise', yt: 'Pr1ieGZ5atk', cue: 'Curl pelvis up toward ribs without swinging momentum.' },
      { id: '39', name: 'Ab Wheel Rollout', group: 'Core', equip: 'Barbell', side: 'front', sets: '3 × 8–12', folder: 'Ab_Roller', yt: 'rqiTPdK1c_I', cue: 'Keep ribs tucked and hips from sagging on the return.' },
      { id: '40', name: 'Forearm RKC Plank', group: 'Core', equip: 'Bodyweight', side: 'front', sets: '3 × 30–60 sec', folder: 'Plank', yt: 'ASdvN_XEl_c', cue: 'Pull elbows toward toes and squeeze glutes for maximum tension.' },
      { id: '59', name: 'Cable Woodchopper', group: 'Core', equip: 'Cable', side: 'front', sets: '3 × 12 / side', folder: 'Cable_Woodchoppers', yt: 'pA488UWB_Qg', cue: 'Rotate through obliques while keeping arms extended and hips braced.' },
      { id: '60', name: 'Weighted Dumbbell Side Bend', group: 'Core', equip: 'Dumbbell', side: 'front', sets: '3 × 12 / side', folder: 'Dumbbell_Side_Bends', yt: 'dL9ZzggmwXj', cue: 'Side-flex torso under control without leaning forward or backward.' }
    ];

    const WARMUPS = [
      { name: 'Upper Body Dynamic Warm-Up', dur: '5 min', folder: 'Arm_Circles', yt: 'mf6CZ5_7dfc', cue: 'Shoulder circles, band pull-aparts, and light push-ups.' },
      { name: 'Lower Body Hip & Ankle Flow', dur: '6 min', folder: 'Bodyweight_Squat', yt: 'DgjiFOKWsfg', cue: '90/90 hip switches, ankle rocks, and glute bridges.' },
      { name: 'Post-Workout Static Stretch', dur: '8 min', folder: 'Seated_Hamstring_Stretch', yt: 'BGBXZHu7jBY', cue: 'Hold 30–45s per side with slow nasal breathing.' }
    ];

    let activeGroup = 'All';
    let activeEquip = 'All';
    let viewSide = 'front';
    let bodyStyle = 'anatomy';

    const STORAGE_KEY = 'pbf_diet_prefs_v1';
    function loadDietPrefs() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? JSON.parse(raw) : null;
      } catch (_) {
        return null;
      }
    }
    function saveDietPrefs(data) {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
      } catch (_) {}
    }

    let toastTimer = null;
    function showToast(msg) {
      const el = document.getElementById('toast');
      if (!el) return;
      el.textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.classList.add('hidden'), 2800);
    }

    window.addEventListener('error', (ev) => {
      const banner = document.getElementById('runtimeErr');
      if (banner) {
        banner.textContent = `Error: ${ev.message || 'Script failed to load'}`;
        banner.classList.remove('hidden');
      }
    });
  </script>
</head>
<body class="bg-bg text-slate-100 pb-20 sm:pb-8">
  <div id="runtimeErr" class="hidden bg-red-950/90 border-b border-red-500/50 text-red-200 text-xs px-4 py-2 text-center"></div>

  <header class="sticky top-0 z-30 bg-bg/90 backdrop-blur border-b border-line">
    <div class="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="brand-logo-mark w-11 h-11 rounded-xl flex items-center justify-center overflow-hidden shrink-0" aria-hidden="true">
          <img src="Gemini_Generated_Image_d0afcd4418345716_2.png"
               alt="Pradeep Baisla Fitness Logo"
               class="w-full h-full object-cover"
               onerror="this.classList.add('hidden'); this.nextElementSibling.classList.remove('hidden');" />
          <span class="hidden font-display font-bold text-xs tracking-tight text-lime">PB</span>
        </div>
        <div class="min-w-0">
          <h1 class="font-display font-bold text-lg sm:text-xl leading-tight truncate">Pradeep Baisla Fitness</h1>
        </div>
      </div>
      <nav class="hidden sm:flex items-center gap-2">
        <button type="button" data-tab="workouts" class="tab-btn px-4 py-2 rounded-xl text-xs font-bold bg-lime text-bg">Workouts & 3D</button>
        <button type="button" data-tab="warmups" class="tab-btn px-4 py-2 rounded-xl text-xs font-semibold tile-3d text-muted">Warm-Ups</button>
        <button type="button" data-tab="diet" class="tab-btn px-4 py-2 rounded-xl text-xs font-semibold tile-3d text-muted">Indian Diet</button>
        <button type="button" data-tab="coach" class="tab-btn px-4 py-2 rounded-xl text-xs font-semibold tile-3d text-muted">Coach</button>
      </nav>
      <a href="https://wa.me/919213131327?text=Hi%20Pradeep%2C%20I%20want%20to%20start%20coaching."
         target="_blank" rel="noopener noreferrer"
         class="px-3.5 py-2 rounded-xl bg-lime text-bg text-xs font-bold shrink-0">WhatsApp</a>
    </div>
  </header>

  <main class="max-w-6xl mx-auto px-4 py-5 space-y-6">
    <!-- Hero & Coaching Proof Strip -->
    <section class="hero-glow border border-line rounded-3xl p-5 sm:p-7 flex flex-col lg:flex-row lg:items-center justify-between gap-6">
      <div class="space-y-3 max-w-2xl">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-surface2 border border-line text-[11px] font-semibold text-lime">
          <span>India & Global Online Coaching</span>
          <span class="text-muted">•</span>
          <span class="text-cyan">Science + Desi Nutrition</span>
        </div>
        <h2 class="font-display font-bold text-2xl sm:text-4xl leading-tight tracking-tight">
          Build Real Muscle, Clean Strength &amp; Sustainable Conditioning.
        </h2>
        <p class="text-xs sm:text-sm text-muted leading-relaxed">
          Explore every muscle group in 3D, follow cable/dumbbell/barbell lifts with form cues, run guided warm-ups, calculate Indian macro meals, and train directly with Coach Pradeep Baisla.
        </p>
        <div class="flex flex-wrap gap-2.5 pt-1">
          <button type="button" data-jump-tab="workouts" class="px-4 py-2.5 rounded-xl bg-lime text-bg text-xs font-bold">Explore 3D Workouts</button>
          <button type="button" data-jump-tab="diet" class="px-4 py-2.5 rounded-xl bg-surface2 border border-line text-xs font-semibold hover:border-lime">Diet Calculator</button>
          <a href="#coaching-plans" class="px-4 py-2.5 rounded-xl bg-bg border border-line text-xs font-semibold text-cyan hover:border-cyan">View Plans</a>
        </div>
      </div>
      <div class="grid grid-cols-3 gap-2.5 sm:gap-3 lg:w-80 shrink-0">
        <div class="tile-3d rounded-2xl p-3.5 text-center">
          <p class="font-display font-bold text-xl sm:text-2xl text-lime tabular-nums">60</p>
          <p class="text-[10px] uppercase tracking-wider text-muted mt-0.5">Lifts</p>
        </div>
        <div class="tile-3d rounded-2xl p-3.5 text-center">
          <p class="font-display font-bold text-xl sm:text-2xl text-cyan tabular-nums">3D</p>
          <p class="text-[10px] uppercase tracking-wider text-muted mt-0.5">Atlas</p>
        </div>
        <div class="tile-3d rounded-2xl p-3.5 text-center">
          <p class="font-display font-bold text-xl sm:text-2xl text-white tabular-nums">1:1</p>
          <p class="text-[10px] uppercase tracking-wider text-muted mt-0.5">Check-Ins</p>
        </div>
      </div>
    </section>

    <!-- Workouts & 3D Anatomy Tab -->
    <section id="tab-workouts" class="space-y-5">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
        <div class="lg:col-span-5 tile-3d rounded-2xl p-4 flex flex-col gap-3">
          <div class="flex items-center justify-between gap-2">
            <div>
              <p class="text-[10px] uppercase tracking-wider text-cyan font-semibold">Interactive Atlas</p>
              <h2 id="anatomyActiveLabel" class="font-display font-bold text-base">All Muscles</h2>
            </div>
            <span id="anatomyStatus" class="text-[11px] text-muted">Loading 3D…</span>
          </div>
          <div id="anatomyCanvasWrap" class="w-full h-80 sm:h-96 rounded-xl bg-bg border border-line relative overflow-hidden"></div>
          <div class="flex flex-wrap gap-2">
            <button type="button" id="styleBodyBtn" class="px-3 py-1.5 rounded-xl bg-surface2 border border-line text-xs font-semibold">Style: Anatomy</button>
            <button type="button" id="flipBodyBtn" class="px-3 py-1.5 rounded-xl bg-surface2 border border-line text-xs font-semibold">View: Front</button>
            <button type="button" id="toggleAutoSpinBtn" class="px-3 py-1.5 rounded-xl bg-surface2 border border-line text-xs font-semibold">Auto-Spin: Off</button>
            <button type="button" id="resetZoomBtn" class="px-3 py-1.5 rounded-xl bg-lime text-bg text-xs font-bold ml-auto">Reset</button>
          </div>
        </div>

        <div class="lg:col-span-7 tile-3d rounded-2xl p-4 space-y-3">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <h2 class="font-display font-bold text-lg">Exercise Library</h2>
            <input id="searchEx" type="search" placeholder="Search lifts, muscles, equipment…"
                   class="w-full sm:w-64 px-3.5 py-2 rounded-xl bg-bg border border-line text-xs text-white placeholder:text-muted focus:outline-none focus:border-lime" />
          </div>
          <div id="muscleChips" class="flex flex-wrap gap-1.5"></div>
          <div id="equipChips" class="flex flex-wrap gap-1.5"></div>
          <div id="exerciseGrid" class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1"></div>
        </div>
      </div>
    </section>

    <!-- Warm-Ups & Stretching Tab -->
    <section id="tab-warmups" class="hidden space-y-4">
      <div class="tile-3d rounded-2xl p-4 flex flex-wrap items-center justify-between gap-4">
        <div>
          <p class="text-[10px] uppercase tracking-wider text-lime font-semibold">Interval Timer</p>
          <p id="timerDisplay" class="font-display font-bold text-3xl tabular-nums">00:45</p>
        </div>
        <div class="flex gap-2">
          <button type="button" id="timerToggle" class="px-4 py-2 rounded-xl bg-lime text-bg text-xs font-bold">Start</button>
          <button type="button" id="timerReset" class="px-4 py-2 rounded-xl bg-surface2 border border-line text-xs font-semibold">Reset</button>
        </div>
      </div>
      <div id="warmupGrid" class="grid grid-cols-1 sm:grid-cols-3 gap-4"></div>
    </section>

    <!-- Indian Diet Planner Tab -->
    <section id="tab-diet" class="hidden space-y-4">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
        <form id="dietForm" class="lg:col-span-5 tile-3d rounded-2xl p-4 grid grid-cols-2 gap-3">
          <label class="text-xs text-muted space-y-1">Age
            <input id="dAge" type="number" value="26" class="w-full px-3 py-2 rounded-xl bg-bg border border-line text-white" />
          </label>
          <label class="text-xs text-muted space-y-1">Sex
            <select id="dSex" class="w-full px-3 py-2 rounded-xl bg-bg border border-line text-white">
              <option value="male">Male</option>
              <option value="female">Female</option>
            </select>
          </label>
          <label class="text-xs text-muted space-y-1">Height (cm)
            <input id="dHeight" type="number" value="175" class="w-full px-3 py-2 rounded-xl bg-bg border border-line text-white" />
          </label>
          <label class="text-xs text-muted space-y-1">Weight (kg)
            <input id="dWeight" type="number" value="75" class="w-full px-3 py-2 rounded-xl bg-bg border border-line text-white" />
          </label>
          <label class="text-xs text-muted space-y-1">Goal
            <select id="dGoal" class="w-full px-3 py-2 rounded-xl bg-bg border border-line text-white">
              <option value="recomp">Recomp</option>
              <option value="cut">Fat Loss</option>
              <option value="bulk">Muscle Gain</option>
            </select>
          </label>
          <label class="text-xs text-muted space-y-1">Diet Type
            <select id="dDiet" class="w-full px-3 py-2 rounded-xl bg-bg border border-line text-white">
              <option value="nonveg">Non-Veg</option>
              <option value="egg">Eggetarian</option>
              <option value="veg">Vegetarian</option>
            </select>
          </label>
          <button type="submit" class="col-span-2 py-2.5 rounded-xl bg-lime text-bg text-xs font-bold">Calculate Macros</button>
        </form>

        <div class="lg:col-span-7 tile-3d rounded-2xl p-4 space-y-4">
          <div class="grid grid-cols-3 gap-3 text-center">
            <div class="p-3 rounded-2xl bg-bg border border-line">
              <p class="text-[10px] uppercase text-muted">Calories</p>
              <p id="mCal" class="font-display font-bold text-xl text-lime tabular-nums">—</p>
            </div>
            <div class="p-3 rounded-2xl bg-bg border border-line">
              <p class="text-[10px] uppercase text-muted">Protein</p>
              <p id="mPro" class="font-display font-bold text-xl text-cyan tabular-nums">—</p>
            </div>
            <div class="p-3 rounded-2xl bg-bg border border-line">
              <p class="text-[10px] uppercase text-muted">Carbs / Fat</p>
              <p id="mCF" class="font-display font-bold text-sm text-white pt-1 tabular-nums">—</p>
            </div>
          </div>
          <div id="mealList" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
        </div>
      </div>
    </section>

    <!-- Coach Tab -->
    <section id="tab-coach" class="hidden">
      <div class="tile-3d rounded-2xl p-6 max-w-2xl space-y-4">
        <p class="text-[10px] uppercase tracking-widest text-lime font-semibold">Head Coach</p>
        <h2 class="font-display font-bold text-2xl">Pradeep Baisla</h2>
        <p class="text-sm text-muted leading-relaxed">
          Personalized strength programming, Indian macro coaching, weekly check-ins, and form reviews over WhatsApp.
        </p>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 text-xs">
          <div class="p-3 rounded-xl bg-bg border border-line">
            <p class="font-semibold text-white">Custom Splits</p>
            <p class="text-muted mt-0.5">Home, gym, or travel setups.</p>
          </div>
          <div class="p-3 rounded-xl bg-bg border border-line">
            <p class="font-semibold text-white">Desi Macros</p>
            <p class="text-muted mt-0.5">Roti, dal, paneer, eggs &amp; chicken.</p>
          </div>
          <div class="p-3 rounded-xl bg-bg border border-line">
            <p class="font-semibold text-white">Form Audits</p>
            <p class="text-muted mt-0.5">Video lift feedback on WhatsApp.</p>
          </div>
        </div>
        <div class="flex flex-wrap gap-3">
          <a href="https://wa.me/919213131327?text=Hi%20Pradeep%2C%20I%20would%20like%201-on-1%20coaching%20details."
             target="_blank" rel="noopener noreferrer"
             class="px-5 py-2.5 rounded-xl bg-lime text-bg text-xs font-bold">Chat on WhatsApp (+91 92131 31327)</a>
        </div>
      </div>
    </section>

    <!-- Coaching Plans & FAQ -->
    <section id="coaching-plans" class="space-y-4 pt-2">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2">
        <div>
          <p class="text-[10px] uppercase tracking-widest text-lime font-semibold">Transformation Programs</p>
          <h2 class="font-display font-bold text-xl sm:text-2xl">Start With Coach Pradeep Baisla</h2>
        </div>
        <p class="text-xs text-muted">Direct WhatsApp onboarding • No generic PDFs</p>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div class="tile-3d rounded-2xl p-5 flex flex-col justify-between gap-4">
          <div class="space-y-2">
            <p class="text-[10px] uppercase tracking-wider text-cyan font-semibold">Foundation</p>
            <h3 class="font-display font-bold text-lg">Lean Starter</h3>
            <p class="text-xs text-muted">Custom training split, Indian macro targets, and bi-weekly adjustments.</p>
          </div>
          <a href="https://wa.me/919213131327?text=Hi%20Pradeep%2C%20I%20want%20details%20for%20the%20Lean%20Starter%20plan."
             target="_blank" rel="noopener noreferrer"
             class="text-center py-2.5 rounded-xl bg-surface2 border border-line text-xs font-semibold hover:border-lime">Enquire on WhatsApp</a>
        </div>
        <div class="tile-3d rounded-2xl p-5 flex flex-col justify-between gap-4 ring-1 ring-lime/50">
          <div class="space-y-2">
            <p class="text-[10px] uppercase tracking-wider text-lime font-semibold">Most Popular</p>
            <h3 class="font-display font-bold text-lg">1-on-1 Transformation</h3>
            <p class="text-xs text-muted">Weekly check-ins, lift form video reviews, travel swaps, and priority chat.</p>
          </div>
          <a href="https://wa.me/919213131327?text=Hi%20Pradeep%2C%20I%20want%20to%20join%201-on-1%20Transformation."
             target="_blank" rel="noopener noreferrer"
             class="text-center py-2.5 rounded-xl bg-lime text-bg text-xs font-bold">Book Coaching</a>
        </div>
        <div class="tile-3d rounded-2xl p-5 flex flex-col justify-between gap-4">
          <div class="space-y-2">
            <p class="text-[10px] uppercase tracking-wider text-cyan font-semibold">Performance</p>
            <h3 class="font-display font-bold text-lg">Strength &amp; Recomp</h3>
            <p class="text-xs text-muted">Periodized barbell/cable progression, mobility protocols, and peak prep.</p>
          </div>
          <a href="https://wa.me/919213131327?text=Hi%20Pradeep%2C%20I%20want%20details%20for%20Strength%20%26%20Recomp."
             target="_blank" rel="noopener noreferrer"
             class="text-center py-2.5 rounded-xl bg-surface2 border border-line text-xs font-semibold hover:border-lime">Enquire on WhatsApp</a>
        </div>
      </div>

      <div class="tile-3d rounded-2xl p-5 space-y-2.5">
        <p class="text-[10px] uppercase tracking-wider text-muted font-semibold">Quick Answers</p>
        <details class="rounded-xl bg-bg border border-line px-4 py-3">
          <summary class="text-xs font-semibold cursor-pointer">Can I follow the diet plan as a vegetarian or hosteler?</summary>
          <p class="text-xs text-muted mt-2 leading-relaxed">Yes. Use the Diet tab to switch between Veg, Egg, and Non-Veg macros, and Pradeep adapts portions to mess/tiffin food during check-ins.</p>
        </details>
        <details class="rounded-xl bg-bg border border-line px-4 py-3">
          <summary class="text-xs font-semibold cursor-pointer">How do I publish this single file on GitHub Pages?</summary>
          <p class="text-xs text-muted mt-2 leading-relaxed">Upload this file as <code class="text-lime">index.html</code> to a public GitHub repository and enable Settings → Pages from the <code class="text-lime">main</code> branch.</p>
        </details>
      </div>
    </section>
  </main>

  <footer class="max-w-6xl mx-auto px-4 pt-2 pb-24 sm:pb-8 text-[11px] text-muted flex flex-col sm:flex-row items-start sm:items-center justify-between gap-2 border-t border-line/60">
    <p>© <span id="yr">2026</span> Pradeep Baisla Fitness • Website created by Vivek Kumar (9555559529)</p>
    <p>3D Atlas: Z-Anatomy / BodyParts3D (CC BY-SA 4.0) • Photos: Free Exercise DB</p>
  </footer>

  <!-- Exercise Form Modal -->
  <div id="modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="tile-3d rounded-3xl max-w-lg w-full p-5 space-y-4">
      <div class="flex items-start justify-between gap-3">
        <div>
          <p id="modMuscle" class="text-[10px] uppercase tracking-wider text-lime font-semibold"></p>
          <h3 id="modTitle" class="font-display font-bold text-xl"></h3>
        </div>
        <button type="button" id="modClose" class="px-2.5 py-1 rounded-lg bg-bg border border-line text-xs text-muted hover:text-white">✕</button>
      </div>
      <div class="photo-box rounded-2xl h-52 p-4 flex items-center justify-center overflow-hidden">
        <img id="modImg" data-fallbacks="" data-try="0" alt="" onerror="window.__handleExImgError(this)" class="max-h-full max-w-full object-contain" />
      </div>
      <p id="modCue" class="text-xs sm:text-sm text-slate-200 leading-relaxed"></p>
      <div class="flex items-center justify-between gap-3 pt-1">
        <a id="modYt" href="#" target="_blank" rel="noopener noreferrer" class="px-4 py-2.5 rounded-xl bg-lime text-bg text-xs font-bold">Watch Video ↗</a>
        <button type="button" id="modDone" class="px-4 py-2.5 rounded-xl bg-surface2 border border-line text-xs font-semibold">Done</button>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="hidden fixed bottom-20 sm:bottom-6 left-1/2 -translate-x-1/2 z-50 px-4 py-2.5 rounded-xl bg-lime text-bg text-xs font-bold shadow-lg"></div>

  <!-- Mobile Bottom Navigation -->
  <nav class="sm:hidden fixed bottom-0 inset-x-0 z-40 bg-bg/95 backdrop-blur border-t border-line grid grid-cols-4 text-[11px] font-semibold">
    <button type="button" data-tab="workouts" class="nav-b py-3 text-lime">Workouts</button>
    <button type="button" data-tab="warmups" class="nav-b py-3 text-muted">Warm-Ups</button>
    <button type="button" data-tab="diet" class="nav-b py-3 text-muted">Diet</button>
    <button type="button" data-tab="coach" class="nav-b py-3 text-muted">Coach</button>
  </nav>

  <script>
    const anatomyEngine = (() => {
      const wrap = document.getElementById('anatomyCanvasWrap');
      const statusEl = document.getElementById('anatomyStatus');
      if (!wrap || !window.THREE) {
        if (statusEl) statusEl.textContent = 'WebGL unavailable';
        return {};
      }

      const scene = new THREE.Scene();
      scene.background = new THREE.Color(0x07090d);

      const width = wrap.clientWidth || 400;
      const height = Math.max(260, wrap.clientHeight || 360);
      const camera = new THREE.PerspectiveCamera(38, width / height, 0.1, 40);

      const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
      renderer.setSize(width, height);
      renderer.outputEncoding = THREE.sRGBEncoding;
      wrap.innerHTML = '';
      wrap.appendChild(renderer.domElement);

      // 4-point anatomical studio lighting
      scene.add(new THREE.AmbientLight(0xdbeafe, 0.75));
      const keyLight = new THREE.DirectionalLight(0xffffff, 1.35);
      keyLight.position.set(2.4, 3.8, 3.2);
      scene.add(keyLight);
      const rimLight = new THREE.DirectionalLight(0x38bdf8, 0.85);
      rimLight.position.set(-3.2, 2.2, -2.6);
      scene.add(rimLight);
      const fillLight = new THREE.DirectionalLight(0x8ef01e, 0.35);
      fillLight.position.set(0, 1.2, -3.5);
      scene.add(fillLight);

      const root = new THREE.Group();
      scene.add(root);

      const GROUP_FOCUS = {
        All: { pos: [0, 1.02, 3.35], look: [0, 0.92, 0], side: 'front' },
        Chest: { pos: [0.22, 1.36, 1.95], look: [0, 1.3, 0.05], side: 'front' },
        Back: { pos: [-0.25, 1.3, -2.15], look: [0, 1.22, -0.04], side: 'back' },
        Shoulders: { pos: [0.55, 1.52, 2.05], look: [0, 1.38, 0], side: 'front' },
        Biceps: { pos: [0.95, 1.26, 1.75], look: [0.28, 1.18, 0.02], side: 'front' },
        Triceps: { pos: [0.95, 1.26, -1.75], look: [0.28, 1.18, -0.02], side: 'back' },
        Forearms: { pos: [1.08, 1.02, 1.7], look: [0.38, 0.96, 0.02], side: 'front' },
        Legs: { pos: [0.28, 0.65, 2.55], look: [0, 0.56, 0], side: 'front' },
        Glutes: { pos: [0.18, 0.98, -2.15], look: [0, 0.88, -0.05], side: 'back' },
        Core: { pos: [0.15, 1.14, 1.95], look: [0, 1.08, 0.05], side: 'front' }
      };

      camera.position.set(...GROUP_FOCUS.All.pos);

      const GROUP_TOKENS = {
        Chest: ['pectoral', 'chest', 'sternocostal', 'clavicular'],
        Back: ['latissimus', 'trapezius', 'rhomboid', 'erector', 'infraspinatus', 'teres', 'lat_'],
        Shoulders: ['deltoid', 'delt', 'supraspinatus', 'subscapularis', 'acromio', 'rotator'],
        Biceps: ['biceps_brachii', 'brachialis', 'coracobrachialis'],
        Triceps: ['triceps', 'anconeus'],
        Forearms: ['brachioradialis', 'flexor_carpi', 'extensor_carpi', 'pronator', 'supinator', 'forearm'],
        Legs: ['quadriceps', 'rectus_femoris', 'vastus', 'sartorius', 'gracilis', 'adductor', 'gastrocnemius', 'soleus', 'tibialis', 'fibularis', 'biceps_femoris', 'semitendinosus', 'semimembranosus'],
        Glutes: ['gluteus', 'gluteal', 'piriformis'],
        Core: ['rectus_abdominis', 'oblique', 'transversus', 'abdomen']
      };

      const muscleMeshes = [];
      let targetCamPos = new THREE.Vector3(...GROUP_FOCUS.All.pos);
      let targetLookAt = new THREE.Vector3(...GROUP_FOCUS.All.look);
      let currentLookAt = targetLookAt.clone();
      let orbitYawOffset = 0;
      let autoSpin = false;
      let focusPulse = 0;

      function anatomyMat() {
        return new THREE.MeshStandardMaterial({ color: 0x7f1d1d, roughness: 0.42, metalness: 0.05, side: THREE.DoubleSide });
      }
      function mannequinMat() {
        return new THREE.MeshPhysicalMaterial({ color: 0xe2e8f0, roughness: 0.22, clearcoat: 0.72, side: THREE.DoubleSide });
      }
      const activeAllMat = new THREE.MeshStandardMaterial({ color: 0x991b1b, roughness: 0.36, metalness: 0.06, side: THREE.DoubleSide });
      const activeHighlightMat = new THREE.MeshStandardMaterial({
        color: 0xdc2626,
        emissive: new THREE.Color(0x8ef01e),
        emissiveIntensity: 0.65,
        roughness: 0.28,
        side: THREE.DoubleSide
      });

      function matchesGroup(mesh, group) {
        if (!group || group === 'All') return false;
        const key = String(mesh.userData.key || '').toLowerCase();
        if (group === 'Biceps' && key.includes('femoris')) return false;
        if (group === 'Legs' && key.includes('brachii')) return false;
        const tokens = GROUP_TOKENS[group] || [];
        if (tokens.some((t) => key.includes(t))) return true;

        const c = mesh.userData.normCenter;
        if (!c) return false;
        const ax = Math.abs(c.x);
        if (group === 'Shoulders') return c.y >= 1.26 && c.y <= 1.58 && ax >= 0.14 && ax <= 0.56;
        if (group === 'Chest') return c.y >= 1.16 && c.y <= 1.46 && ax <= 0.28 && c.z > 0.02;
        if (group === 'Back') return c.y >= 0.92 && c.y <= 1.52 && ax <= 0.36 && c.z < -0.02;
        if (group === 'Shoulders') return c.y >= 1.32 && c.y <= 1.54 && ax >= 0.18 && ax <= 0.44;
        if (group === 'Biceps') return c.y >= 1.06 && c.y <= 1.32 && ax >= 0.24 && ax <= 0.52 && c.z >= -0.02;
        if (group === 'Triceps') return c.y >= 1.06 && c.y <= 1.32 && ax >= 0.24 && ax <= 0.52 && c.z < -0.02;
        if (group === 'Forearms') return c.y >= 0.78 && c.y <= 1.06 && ax >= 0.26 && ax <= 0.62;
        if (group === 'Glutes') return c.y >= 0.78 && c.y <= 1.02 && ax <= 0.26 && c.z < -0.03;
        if (group === 'Core') return c.y >= 0.92 && c.y <= 1.2 && ax <= 0.22 && c.z > 0.03;
        if (group === 'Legs') return c.y >= 0.06 && c.y <= 0.86 && ax <= 0.34;
        return false;
      }

      function applyHighlight() {
        const label = document.getElementById('anatomyActiveLabel');
        if (label) label.textContent = activeGroup === 'All' ? 'All Muscles' : `${activeGroup} Muscles`;
        for (const mesh of muscleMeshes) {
          if (activeGroup === 'All') {
            mesh.material = bodyStyle === 'mannequin' ? mesh.userData.mannequinMat : activeAllMat;
          } else if (matchesGroup(mesh, activeGroup)) {
            mesh.material = activeHighlightMat;
          } else {
            mesh.material = bodyStyle === 'mannequin' ? mesh.userData.mannequinMat : mesh.userData.anatomyMat;
          }
        }
      }

      function buildFallbackBody() {
        while (root.children.length) root.remove(root.children[0]);
        muscleMeshes.length = 0;
        const parts = [
          ['chest_pectoralis', [0, 1.32, 0.09], [0.22, 0.14, 0.12]],
          ['back_latissimus', [0, 1.24, -0.08], [0.24, 0.22, 0.1]],
          ['deltoid_l', [0.3, 1.4, 0], [0.1, 0.11, 0.11]],
          ['deltoid_r', [-0.3, 1.4, 0], [0.1, 0.11, 0.11]],
          ['biceps_brachii_l', [0.36, 1.19, 0.05], [0.07, 0.14, 0.07]],
          ['triceps_l', [0.36, 1.19, -0.05], [0.07, 0.14, 0.07]],
          ['forearm_l', [0.42, 0.94, 0.04], [0.06, 0.15, 0.06]],
          ['rectus_abdominis', [0, 1.08, 0.09], [0.14, 0.22, 0.08]],
          ['gluteus_maximus', [0, 0.9, -0.1], [0.2, 0.14, 0.11]],
          ['quadriceps_l', [0.14, 0.62, 0.03], [0.11, 0.28, 0.12]],
          ['quadriceps_r', [-0.14, 0.62, 0.03], [0.11, 0.28, 0.12]]
        ];
        parts.forEach(([key, pos, size]) => {
          const geo = new THREE.BoxGeometry(size[0] * 2, size[1] * 2, size[2] * 2);
          const mesh = new THREE.Mesh(geo, anatomyMat());
          mesh.position.set(pos[0], pos[1], pos[2]);
          mesh.userData.key = key;
          mesh.userData.normCenter = new THREE.Vector3(pos[0], pos[1], pos[2]);
          mesh.userData.anatomyMat = anatomyMat();
          mesh.userData.mannequinMat = mannequinMat();
          root.add(mesh);
          muscleMeshes.push(mesh);
        });
        applyHighlight();
        if (statusEl) statusEl.textContent = '3D Fallback Active';
      }

      function mountModel(model) {
        while (root.children.length) root.remove(root.children[0]);
        muscleMeshes.length = 0;
        const box = new THREE.Box3().setFromObject(model);
        const center = box.isEmpty() ? new THREE.Vector3() : box.getCenter(new THREE.Vector3());
        const size = box.isEmpty() ? new THREE.Vector3(1, 1.72, 0.4) : box.getSize(new THREE.Vector3());
        const maxDim = Math.max(size.x, size.y, size.z) || 1;
        const scale = 1.72 / maxDim;

        model.scale.setScalar(scale);
        model.position.set(-center.x * scale, -box.min.y * scale, -center.z * scale);

        model.traverse((node) => {
          if (!node.isMesh) return;
          const key = node.name || (node.parent && node.parent.name) || 'muscle';
          const lower = key.toLowerCase();
          if (lower.includes('bone') || lower.includes('skull') || lower.includes('teeth')) {
            node.material = new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 0.65 });
          } else {
            node.userData.key = key;
            const nBox = new THREE.Box3().setFromObject(node);
            const nCenter = nBox.isEmpty() ? new THREE.Vector3() : nBox.getCenter(new THREE.Vector3());
            // Convert to normalized root-aligned coordinates (height ~1.72)
            node.userData.normCenter = new THREE.Vector3(
              (nCenter.x - center.x) * scale,
              (nCenter.y - box.min.y) * scale,
              (nCenter.z - center.z) * scale
            );
            node.userData.anatomyMat = anatomyMat();
            node.userData.mannequinMat = mannequinMat();
            node.material = node.userData.anatomyMat;
            muscleMeshes.push(node);
          }
        });
        root.add(model);
        applyHighlight();
        if (statusEl) statusEl.textContent = 'Z-Anatomy 3D Loaded';
      }

      const GLB_URLS = [
        'https://cdn.jsdelivr.net/gh/kalibismail/hoik-muscle-model@main/muscles.glb',
        'https://raw.githubusercontent.com/kalibismail/hoik-muscle-model/main/muscles.glb'
      ];

      let glbRetries = 0;
      function loadGlb(idx = 0) {
        if (!THREE.GLTFLoader) {
          if (glbRetries < 6) {
            glbRetries++;
            setTimeout(() => loadGlb(idx), 400);
            return;
          }
          buildFallbackBody();
          return;
        }
        if (idx >= GLB_URLS.length) {
          buildFallbackBody();
          return;
        }
        if (statusEl) statusEl.textContent = idx === 0 ? 'Loading 3D…' : 'Retrying CDN…';
        const loader = new THREE.GLTFLoader();
        loader.load(
          GLB_URLS[idx],
          (gltf) => {
            if (gltf && gltf.scene) mountModel(gltf.scene);
            else loadGlb(idx + 1);
          },
          undefined,
          () => loadGlb(idx + 1)
        );
      }

      loadGlb(0);

      function detectGroupFromHit(hitMesh) {
        if (!hitMesh) return null;
        const groupOrder = ['Shoulders', 'Chest', 'Back', 'Biceps', 'Triceps', 'Forearms', 'Glutes', 'Core', 'Legs'];
        for (const g of groupOrder) {
          if (matchesGroup(hitMesh, g)) return g;
        }
        return null;
      }

      // Pointer orbit drag + tap-to-select muscle raycasting
      const raycaster = new THREE.Raycaster();
      const pointer = new THREE.Vector2();
      let isDragging = false;
      let pointerMoved = false;
      let lastX = 0;
      let lastY = 0;
      let dragStartX = 0;
      let dragStartY = 0;
      let orbitPitch = 0.08;

      function updatePointer(clientX, clientY) {
        const rect = renderer.domElement.getBoundingClientRect();
        pointer.x = ((clientX - rect.left) / Math.max(1, rect.width)) * 2 - 1;
        pointer.y = -((clientY - rect.top) / Math.max(1, rect.height)) * 2 + 1;
      }

      renderer.domElement.addEventListener('pointerdown', (e) => {
        isDragging = true;
        pointerMoved = false;
        lastX = dragStartX = e.clientX;
        lastY = dragStartY = e.clientY;
        renderer.domElement.setPointerCapture?.(e.pointerId);
      });

      renderer.domElement.addEventListener('pointermove', (e) => {
        if (!isDragging) {
          updatePointer(e.clientX, e.clientY);
          raycaster.setFromCamera(pointer, camera);
          const hits = raycaster.intersectObjects(muscleMeshes, false);
          renderer.domElement.style.cursor = hits.length ? 'pointer' : 'grab';
          return;
        }
        const dx = e.clientX - lastX;
        const dy = e.clientY - lastY;
        if (Math.hypot(e.clientX - dragStartX, e.clientY - dragStartY) > 5) {
          pointerMoved = true;
        }
        lastX = e.clientX;
        lastY = e.clientY;
        orbitYawOffset += dx * 0.012;
        orbitPitch = Math.max(-0.45, Math.min(0.65, orbitPitch + dy * 0.008));
      });

      function endDrag(e) {
        if (!isDragging) return;
        isDragging = false;
        if (!pointerMoved && e) {
          updatePointer(e.clientX, e.clientY);
          raycaster.setFromCamera(pointer, camera);
          const hits = raycaster.intersectObjects(muscleMeshes, false);
          const detected = hits.length ? detectGroupFromHit(hits[0].object) : null;
          if (detected && typeof window.selectMuscleGroup === 'function') {
            window.selectMuscleGroup(detected);
          }
        }
      }

      renderer.domElement.addEventListener('pointerup', endDrag);
      renderer.domElement.addEventListener('pointercancel', () => { isDragging = false; });

      function setGroup(group) {
        activeGroup = group || 'All';
        orbitYawOffset = 0;
        const focus = GROUP_FOCUS[activeGroup] || GROUP_FOCUS.All;
        targetCamPos.set(focus.pos[0], focus.pos[1], focus.pos[2]);
        targetLookAt.set(focus.look[0], focus.look[1], focus.look[2]);
        viewSide = focus.side || 'front';
        const flipBtn = document.getElementById('flipBodyBtn');
        if (flipBtn) flipBtn.textContent = viewSide === 'back' ? 'View: Back' : 'View: Front';
        focusPulse = 1;
        applyHighlight();
      }

      function setSide(side) {
        viewSide = side === 'back' ? 'back' : 'front';
        orbitYawOffset = 0;
        const focus = GROUP_FOCUS[activeGroup] || GROUP_FOCUS.All;
        const zMag = Math.abs(focus.pos[2]);
        targetCamPos.set(focus.pos[0], focus.pos[1], viewSide === 'back' ? -zMag : zMag);
        const flipBtn = document.getElementById('flipBodyBtn');
        if (flipBtn) flipBtn.textContent = viewSide === 'back' ? 'View: Back' : 'View: Front';
      }

      function setStyle(style) {
        bodyStyle = style === 'mannequin' ? 'mannequin' : 'anatomy';
        applyHighlight();
      }

      function resetZoom() {
        orbitYawOffset = 0;
        orbitPitch = 0.08;
        setGroup('All');
        if (typeof window.onGroupReset === 'function') window.onGroupReset();
      }

      function toggleAutoSpin() {
        autoSpin = !autoSpin;
        const btn = document.getElementById('toggleAutoSpinBtn');
        if (btn) {
          btn.textContent = autoSpin ? 'Auto-Spin: On' : 'Auto-Spin: Off';
          btn.classList.toggle('text-lime', autoSpin);
        }
      }

      function resize() {
        const w = wrap.clientWidth;
        const h = Math.max(260, wrap.clientHeight);
        if (!w || !h) return;
        camera.aspect = w / h;
        camera.updateProjectionMatrix();
        renderer.setSize(w, h);
      }

      window.addEventListener('resize', resize);
      document.addEventListener('visibilitychange', () => {
        if (!document.hidden) resize();
      });
      requestAnimationFrame(resize);

      let lastTime = performance.now();
      function animate(now) {
        requestAnimationFrame(animate);
        const dt = Math.min(0.05, (now - lastTime) / 1000);
        lastTime = now;

        if (autoSpin && !isDragging) {
          orbitYawOffset += dt * 0.55;
        }

        // Orbit targetCamPos around targetLookAt by orbitYawOffset & orbitPitch
        const offset = targetCamPos.clone().sub(targetLookAt);
        const radius = Math.hypot(offset.x, offset.z) || 0.001;
        const baseYaw = Math.atan2(offset.x, offset.z);
        const yaw = baseYaw + orbitYawOffset;
        const desiredPos = new THREE.Vector3(
          targetLookAt.x + Math.sin(yaw) * radius,
          targetLookAt.y + offset.y + orbitPitch * 0.55,
          targetLookAt.z + Math.cos(yaw) * radius
        );

        camera.position.lerp(desiredPos, 1 - Math.exp(-7 * dt));
        currentLookAt.lerp(targetLookAt, 1 - Math.exp(-8 * dt));
        camera.lookAt(currentLookAt);

        if (focusPulse > 0) {
          focusPulse = Math.max(0, focusPulse - dt * 1.8);
          activeHighlightMat.emissiveIntensity = 0.55 + Math.sin(focusPulse * Math.PI) * 0.55;
        }

        renderer.render(scene, camera);
      }
      requestAnimationFrame(animate);

      return { setGroup, setSide, setStyle, resetZoom, toggleAutoSpin, resize };
    })();

    // --- UI Rendering & Interactivity ---
    function getPhotoUrls(folder, index = 1) {
      const aliases = FOLDER_ALIASES[folder] || [folder];
      const urls = [];
      for (const f of aliases) {
        for (const cdn of PHOTO_CDNS) {
          urls.push(`${cdn}${encodeURIComponent(f)}/${index}.jpg`);
        }
      }
      return urls;
    }

    function renderChips() {
      const mWrap = document.getElementById('muscleChips');
      const eWrap = document.getElementById('equipChips');
      if (mWrap) {
        mWrap.innerHTML = GROUPS.map((g) => {
          const active = g === activeGroup;
          return `<button type="button" data-group="${g}" class="px-3 py-1.5 rounded-xl text-xs font-semibold transition ${
            active ? 'bg-lime text-bg' : 'bg-surface2 border border-line text-muted hover:text-white'
          }">${g}</button>`;
        }).join('');
        mWrap.querySelectorAll('[data-group]').forEach((btn) => {
          btn.addEventListener('click', () => {
            activeGroup = btn.dataset.group;
            anatomyEngine.setGroup(activeGroup);
            renderChips();
            renderExercises();
          });
        });
      }
      if (eWrap) {
        eWrap.innerHTML = EQUIPMENTS.map((eq) => {
          const active = eq === activeEquip;
          return `<button type="button" data-equip="${eq}" class="px-3 py-1 rounded-xl text-[11px] font-semibold transition ${
            active ? 'bg-cyan text-bg' : 'bg-bg border border-line text-muted hover:text-white'
          }">${eq}</button>`;
        }).join('');
        eWrap.querySelectorAll('[data-equip]').forEach((btn) => {
          btn.addEventListener('click', () => {
            activeEquip = btn.dataset.equip;
            renderChips();
            renderExercises();
          });
        });
      }
    }

    window.selectMuscleGroup = (group) => {
      if (!GROUPS.includes(group)) return;
      activeGroup = group;
      anatomyEngine.setGroup(group);
      renderChips();
      renderExercises();
    };

    window.onGroupReset = () => {
      activeGroup = 'All';
      activeEquip = 'All';
      const search = document.getElementById('searchEx');
      if (search) search.value = '';
      renderChips();
      renderExercises();
    };

    function renderExercises() {
      const grid = document.getElementById('exerciseGrid');
      if (!grid) return;
      const q = (document.getElementById('searchEx')?.value || '').trim().toLowerCase();
      const filtered = EXERCISES.filter((ex) => {
        const matchGroup = activeGroup === 'All' || ex.group === activeGroup;
        const matchEquip = activeEquip === 'All' || ex.equip === activeEquip;
        const matchQuery = !q || ex.name.toLowerCase().includes(q) || ex.group.toLowerCase().includes(q) || ex.equip.toLowerCase().includes(q);
        return matchGroup && matchEquip && matchQuery;
      });

      if (!filtered.length) {
        grid.innerHTML = `<div class="col-span-full tile-3d rounded-2xl p-6 text-center text-xs text-muted">No exercises match that filter.</div>`;
        return;
      }

      grid.innerHTML = filtered.map((ex) => {
        const urls0 = getPhotoUrls(ex.folder, 0);
        const urls1 = getPhotoUrls(ex.folder, 1);
        const primary = urls0[0] || `${BASE}${ex.folder}/0.jpg`;
        const fallbacks = [...urls0.slice(1), ...urls1].join('|');
        return `
          <article class="tile-3d rounded-2xl p-4 flex flex-col justify-between gap-3">
            <div class="space-y-2.5">
              <div class="photo-box rounded-xl h-36 p-3 relative flex items-center justify-center overflow-hidden">
                <img src="${primary}" data-fallbacks="${fallbacks}" data-try="0" data-frame="0"
                     alt="${ex.name}" onerror="window.__handleExImgError(this)"
                     class="max-h-full max-w-full object-contain cursor-pointer" onclick="openExerciseModal('${ex.id}')" />
                <div class="img-svg-fallback hidden text-center text-slate-800 px-2">
                  <p class="font-display font-bold text-sm">${ex.name}</p>
                  <p class="text-[10px] uppercase tracking-wider text-slate-600">${ex.group} • ${ex.equip}</p>
                </div>
                <button type="button" data-swap-id="${ex.id}"
                        class="absolute bottom-2 right-2 px-2 py-0.5 rounded-lg bg-bg/85 text-lime text-[10px] font-bold border border-line">
                  Peak ⇄
                </button>
              </div>
              <div class="flex items-center justify-between gap-2">
                <span class="text-[10px] uppercase tracking-wider text-cyan font-semibold">${ex.group} • ${ex.equip}</span>
                <span class="text-[11px] font-bold text-lime tabular-nums">${ex.sets}</span>
              </div>
              <h3 class="font-display font-bold text-base leading-snug">${ex.name}</h3>
              <p class="text-xs text-muted leading-relaxed">${ex.cue}</p>
            </div>
            <div class="flex gap-2 pt-1">
              <button type="button" onclick="openExerciseModal('${ex.id}')" class="flex-1 py-2 rounded-xl bg-surface2 border border-line text-xs font-semibold hover:border-lime">Form Guide</button>
              <a href="https://www.youtube.com/watch?v=${ex.yt}" target="_blank" rel="noopener noreferrer" class="px-3 py-2 rounded-xl bg-lime text-bg text-xs font-bold">Video ↗</a>
            </div>
          </article>
        `;
      }).join('');

      grid.querySelectorAll('[data-swap-id]').forEach((btn) => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          const ex = EXERCISES.find((item) => item.id === btn.dataset.swapId);
          const img = btn.parentElement?.querySelector('img');
          if (!ex || !img) return;
          const nextFrame = img.dataset.frame === '1' ? 0 : 1;
          img.dataset.frame = String(nextFrame);
          const nextUrls = getPhotoUrls(ex.folder, nextFrame);
          img.dataset.fallbacks = nextUrls.slice(1).join('|');
          img.dataset.try = '0';
          img.classList.remove('hidden');
          btn.parentElement?.querySelector('.img-svg-fallback')?.classList.add('hidden');
          img.src = nextUrls[0];
          btn.textContent = nextFrame === 1 ? 'Start ⇄' : 'Peak ⇄';
        });
      });
    }

    function renderWarmups() {
      const grid = document.getElementById('warmupGrid');
      if (!grid) return;
      grid.innerHTML = WARMUPS.map((w) => {
        const urls = getPhotoUrls(w.folder, 0);
        const fallbacks = urls.slice(1).join('|');
        return `
          <article class="tile-3d rounded-2xl p-4 space-y-3">
            <div class="photo-box rounded-xl h-32 p-3 flex items-center justify-center overflow-hidden">
              <img src="${urls[0]}" data-fallbacks="${fallbacks}" data-try="0" alt="${w.name}"
                   onerror="window.__handleExImgError(this)" class="max-h-full max-w-full object-contain" />
              <div class="img-svg-fallback hidden text-center text-slate-800 px-2">
                <p class="font-display font-bold text-sm">${w.name}</p>
              </div>
            </div>
            <div class="flex items-center justify-between">
              <h3 class="font-display font-bold text-sm">${w.name}</h3>
              <span class="text-[11px] text-lime font-bold">${w.dur}</span>
            </div>
            <p class="text-xs text-muted">${w.cue}</p>
            <a href="https://www.youtube.com/watch?v=${w.yt}" target="_blank" rel="noopener noreferrer"
               class="inline-block px-3 py-1.5 rounded-xl bg-surface2 border border-line text-xs font-semibold text-cyan">Follow Along ↗</a>
          </article>
        `;
      }).join('');
    }

    // Exercise Detail Modal
    const modal = document.getElementById('modal');
    window.openExerciseModal = (id) => {
      const ex = EXERCISES.find((item) => item.id === id);
      if (!ex || !modal) return;
      document.getElementById('modMuscle').textContent = `${ex.group} • ${ex.equip} • ${ex.sets}`;
      document.getElementById('modTitle').textContent = ex.name;
      document.getElementById('modCue').textContent = ex.cue;
      document.getElementById('modYt').href = `https://www.youtube.com/watch?v=${ex.yt}`;
      const img = document.getElementById('modImg');
      const urls = getPhotoUrls(ex.folder, 0);
      img.dataset.fallbacks = urls.slice(1).join('|');
      img.dataset.try = '0';
      img.src = urls[0];
      img.alt = ex.name;
      modal.classList.remove('hidden');
    };
    function closeModal() {
      modal?.classList.add('hidden');
    }
    document.getElementById('modClose')?.addEventListener('click', closeModal);
    document.getElementById('modDone')?.addEventListener('click', closeModal);
    modal?.addEventListener('click', (e) => { if (e.target === modal) closeModal(); });

    // Warm-up Timer
    let timerSec = 45;
    let timerIv = null;
    function updateTimerDisplay() {
      const el = document.getElementById('timerDisplay');
      if (!el) return;
      const m = String(Math.floor(timerSec / 60)).padStart(2, '0');
      const s = String(timerSec % 60).padStart(2, '0');
      el.textContent = `${m}:${s}`;
    }
    document.getElementById('timerToggle')?.addEventListener('click', (e) => {
      if (timerIv) {
        clearInterval(timerIv);
        timerIv = null;
        e.target.textContent = 'Start';
        return;
      }
      e.target.textContent = 'Pause';
      timerIv = setInterval(() => {
        if (timerSec > 0) {
          timerSec--;
          updateTimerDisplay();
        } else {
          clearInterval(timerIv);
          timerIv = null;
          e.target.textContent = 'Start';
          showToast('Mobility interval complete!');
        }
      }, 1000);
    });
    document.getElementById('timerReset')?.addEventListener('click', () => {
      clearInterval(timerIv);
      timerIv = null;
      timerSec = 45;
      updateTimerDisplay();
      const btn = document.getElementById('timerToggle');
      if (btn) btn.textContent = 'Start';
    });

    // Indian Diet Planner
    function hydrateDietForm() {
      const saved = loadDietPrefs();
      if (!saved) return;
      const map = {
        dAge: saved.age,
        dSex: saved.sex,
        dHeight: saved.height,
        dWeight: saved.weight,
        dGoal: saved.goal,
        dDiet: saved.diet
      };
      Object.entries(map).forEach(([id, val]) => {
        const el = document.getElementById(id);
        if (el && val !== undefined && val !== null) el.value = String(val);
      });
    }

    function calculateDiet(e) {
      if (e) e.preventDefault();
      const age = Number(document.getElementById('dAge')?.value || 26);
      const sex = document.getElementById('dSex')?.value || 'male';
      const height = Number(document.getElementById('dHeight')?.value || 175);
      const weight = Number(document.getElementById('dWeight')?.value || 75);
      const goal = document.getElementById('dGoal')?.value || 'recomp';
      const diet = document.getElementById('dDiet')?.value || 'nonveg';

      saveDietPrefs({ age, sex, height, weight, goal, diet });

      const bmr = 10 * weight + 6.25 * height - 5 * age + (sex === 'male' ? 5 : -161);
      const tdee = bmr * 1.55;
      const cal = Math.round(goal === 'cut' ? tdee - 400 : goal === 'bulk' ? tdee + 300 : tdee);
      const protein = Math.round(weight * 2.0);
      const fat = Math.round((cal * 0.25) / 9);
      const carbs = Math.max(80, Math.round((cal - protein * 4 - fat * 9) / 4));

      const mCal = document.getElementById('mCal');
      const mPro = document.getElementById('mPro');
      const mCF = document.getElementById('mCF');
      if (mCal) mCal.textContent = cal.toLocaleString();
      if (mPro) mPro.textContent = `${protein}g`;
      if (mCF) mCF.textContent = `${carbs}g / ${fat}g`;

      const pools = {
        veg: [
          ['Paneer Bhurji + 2 Phulkas', 'High-protein cottage cheese scramble with whole wheat rotis.'],
          ['Dal Tadka + Jeera Rice + Curd', 'Balanced lentil, slow-carb rice, and probiotic bowl.'],
          ['Moong Chilla + Mint Chutney', 'Savory lentil crepes packed with fiber.'],
          ['Soya Chunk Pulao + Salad', 'Budget-friendly complete plant protein meal.']
        ],
        egg: [
          ['4-Egg Masala Omelette + Toast', 'Fast morning protein & complex carbs.'],
          ['Paneer & Egg Bowl', 'Post-workout recovery with clean fats.'],
          ['Rajma Chawal + 2 Boiled Eggs', 'Classic North Indian comfort macros.'],
          ['Curd Rice + Roasted Peanuts', 'Light evening digestion with crunch.']
        ],
        nonveg: [
          ['Tandoori Chicken + Roti + Salad', 'Lean charred protein with whole grain carbs.'],
          ['Egg White & Oats Bowl', 'Sustained energy before training.'],
          ['Chicken Curry + Basmati Rice', 'Staple dinner for muscle recovery.'],
          ['Grilled Fish / Tuna + Veggies', 'Omega-3 rich lean meal.']
        ]
      };
      const meals = pools[diet] || pools.nonveg;
      const mealList = document.getElementById('mealList');
      if (mealList) {
        mealList.innerHTML = meals.map(([title, desc], i) => `
          <div class="p-3.5 rounded-2xl bg-bg border border-line space-y-1">
            <p class="text-[10px] uppercase tracking-wider text-lime font-semibold">Meal ${i + 1}</p>
            <p class="font-display font-bold text-sm">${title}</p>
            <p class="text-xs text-muted">${desc}</p>
          </div>
        `).join('');
      }
    }
    document.getElementById('dietForm')?.addEventListener('submit', calculateDiet);

    // Tab Navigation & Top Controls
    function switchTab(tabName) {
      ['workouts', 'warmups', 'diet', 'coach'].forEach((t) => {
        document.getElementById(`tab-${t}`)?.classList.toggle('hidden', t !== tabName);
      });
      document.querySelectorAll('.tab-btn').forEach((btn) => {
        const active = btn.dataset.tab === tabName;
        btn.className = active
          ? 'tab-btn px-4 py-2 rounded-xl text-xs font-bold bg-lime text-bg shrink-0'
          : 'tab-btn px-4 py-2 rounded-xl text-xs font-semibold tile-3d text-muted shrink-0';
      });
      document.querySelectorAll('.nav-b').forEach((btn) => {
        const active = btn.dataset.tab === tabName;
        btn.className = `nav-b py-3 ${active ? 'text-lime' : 'text-muted'}`;
      });
      if (tabName === 'workouts') requestAnimationFrame(() => anatomyEngine.resize?.());
    }

    document.querySelectorAll('[data-tab]').forEach((btn) => {
      btn.addEventListener('click', () => switchTab(btn.dataset.tab));
    });
    document.querySelectorAll('[data-jump-tab]').forEach((btn) => {
      btn.addEventListener('click', () => {
        switchTab(btn.dataset.jumpTab);
        document.getElementById(`tab-${btn.dataset.jumpTab}`)?.scrollIntoView({ behavior: 'smooth', block: 'start' });
      });
    });
    const yrEl = document.getElementById('yr');
    if (yrEl) yrEl.textContent = String(new Date().getFullYear());

    document.getElementById('styleBodyBtn')?.addEventListener('click', (e) => {
      bodyStyle = bodyStyle === 'anatomy' ? 'mannequin' : 'anatomy';
      anatomyEngine.setStyle?.(bodyStyle);
      e.target.textContent = bodyStyle === 'mannequin' ? 'Style: Mannequin' : 'Style: Anatomy';
    });

    document.getElementById('flipBodyBtn')?.addEventListener('click', () => {
      anatomyEngine.setSide?.(viewSide === 'front' ? 'back' : 'front');
    });

    document.getElementById('resetZoomBtn')?.addEventListener('click', () => {
      anatomyEngine.resetZoom?.();
    });

    document.getElementById('toggleAutoSpinBtn')?.addEventListener('click', () => {
      anatomyEngine.toggleAutoSpin?.();
    });

    document.getElementById('searchEx')?.addEventListener('input', renderExercises);

    // Initial Boot
    hydrateDietForm();
    renderChips();
    renderExercises();
    renderWarmups();
    calculateDiet();
    updateTimerDisplay();
  </script>
</body>
</html>
