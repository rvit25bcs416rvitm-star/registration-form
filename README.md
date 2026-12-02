<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>College Registration Form</title>
<!--
  College Registration Form
  Made by: VASIYA P
  USN: 1RF25CS418
-->
<style>
  :root {
    --ink: #1d2433;
    --muted: #5b6478;
    --paper: #ffffff;
    --bg: #eef1f7;
    --line: #cfd6e4;
    --brand: #1f3a8a;
    --brand-dark: #162b66;
    --error: #b42318;
    --ok: #157347;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: Georgia, "Times New Roman", serif;
    background: var(--bg);
    color: var(--ink);
    line-height: 1.5;
    padding: 24px 12px 48px;
  }
  .sheet {
    max-width: 820px;
    margin: 0 auto;
    background: var(--paper);
    border: 1px solid var(--line);
    border-radius: 6px;
    overflow: hidden;
  }
  header {
    background: var(--brand);
    color: #fff;
    padding: 28px 32px;
  }
  header h1 { margin: 0 0 4px; font-size: 1.7rem; font-weight: 700; }
  header p { margin: 0; opacity: .85; font-family: Arial, sans-serif; font-size: .95rem; }
  form { padding: 8px 32px 32px; font-family: Arial, Helvetica, sans-serif; }
  fieldset { border: 0; border-top: 2px solid var(--brand); margin: 28px 0 0; padding: 14px 0 0; }
  legend { font-family: Georgia, serif; font-size: 1.15rem; font-weight: 700; color: var(--brand); padding-right: 12px; }
  .grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px 20px; }
  .full { grid-column: 1 / -1; }
  label, .label { display: block; font-size: .9rem; font-weight: 600; margin-bottom: 5px; }
  .req::after { content: " *"; color: var(--error); }
  input[type=text], input[type=email], input[type=tel], input[type=date],
  input[type=number], input[type=password], select, textarea {
    width: 100%;
    padding: 10px 12px;
    font: inherit;
    border: 1px solid var(--line);
    border-radius: 4px;
    background: #fff;
    color: var(--ink);
  }
  textarea { min-height: 80px; resize: vertical; }
  input:focus, select:focus, textarea:focus, button:focus-visible {
    outline: 3px solid #9db4ff;
    outline-offset: 1px;
    border-color: var(--brand);
  }
  .inline { display: flex; gap: 18px; flex-wrap: wrap; padding-top: 6px; }
  .inline label { font-weight: 400; margin: 0; display: flex; align-items: center; gap: 6px; }
  .hint { font-size: .8rem; color: var(--muted); margin-top: 3px; }
  .err { font-size: .8rem; color: var(--error); margin-top: 3px; min-height: 1em; }
  .invalid { border-color: var(--error) !important; }
  .check { display: flex; gap: 8px; align-items: flex-start; font-weight: 400; }
  .actions { display: flex; gap: 12px; margin-top: 28px; flex-wrap: wrap; }
  button {
    font: inherit; font-weight: 700; padding: 12px 26px;
    border-radius: 4px; cursor: pointer; border: 1px solid var(--brand);
  }
  .primary { background: var(--brand); color: #fff; }
  .primary:hover { background: var(--brand-dark); }
  .secondary { background: #fff; color: var(--brand); }
  .secondary:hover { background: #f1f4fc; }
  #result {
    display: none; margin: 24px 32px 32px; padding: 20px;
    border: 1px solid var(--ok); border-radius: 6px; background: #f0faf4;
    font-family: Arial, sans-serif;
  }
  #result h2 { margin: 0 0 10px; color: var(--ok); font-family: Georgia, serif; }
  #result table { width: 100%; border-collapse: collapse; font-size: .92rem; }
  #result td { padding: 6px 8px; border-bottom: 1px solid #cfe8d9; vertical-align: top; }
  #result td:first-child { font-weight: 700; width: 38%; }
  footer { text-align: center; font: .8rem Arial, sans-serif; color: var(--muted); margin-top: 18px; }
  @media (max-width: 620px) {
    .grid { grid-template-columns: 1fr; }
    form { padding: 8px 18px 24px; }
    header { padding: 22px 18px; }
    #result { margin: 18px; }
  }
</style>
</head>
<body>

<div class="sheet">
  <header>
    <h1>College Registration Form</h1>
    <p>Academic Year 2025–26 · Fields marked * are required</p>
  </header>

  <form id="regForm" novalidate>

    <fieldset>
      <legend>Personal details</legend>
      <div class="grid">
        <div>
          <label class="req" for="fname">First name</label>
          <input type="text" id="fname" name="fname" autocomplete="given-name">
          <div class="err"></div>
        </div>
        <div>
          <label class="req" for="lname">Last name</label>
          <input type="text" id="lname" name="lname" autocomplete="family-name">
          <div class="err"></div>
        </div>
        <div>
          <label class="req" for="dob">Date of birth</label>
          <input type="date" id="dob" name="dob">
          <div class="err"></div>
        </div>
        <div>
          <span class="label req">Gender</span>
          <div class="inline" role="radiogroup" aria-label="Gender">
            <label><input type="radio" name="gender" value="Female"> Female</label>
            <label><input type="radio" name="gender" value="Male"> Male</label>
            <label><input type="radio" name="gender" value="Other"> Other</label>
          </div>
          <div class="err" id="genderErr"></div>
        </div>
        <div>
          <label class="req" for="father">Father's / guardian's name</label>
          <input type="text" id="father" name="father">
          <div class="err"></div>
        </div>
        <div>
          <label for="blood">Blood group</label>
          <select id="blood" name="blood">
            <option value="">Select</option>
            <option>A+</option><option>A-</option><option>B+</option><option>B-</option>
            <option>AB+</option><option>AB-</option><option>O+</option><option>O-</option>
          </select>
        </div>
      </div>
    </fieldset>

    <fieldset>
      <legend>Contact details</legend>
      <div class="grid">
        <div>
          <label class="req" for="email">Email</label>
          <input type="email" id="email" name="email" autocomplete="email">
          <div class="err"></div>
        </div>
        <div>
          <label class="req" for="phone">Mobile number</label>
          <input type="tel" id="phone" name="phone" maxlength="10" inputmode="numeric" autocomplete="tel">
          <div class="hint">10 digits, starting with 6–9</div>
          <div class="err"></div>
        </div>
        <div class="full">
          <label class="req" for="address">Address</label>
          <textarea id="address" name="address"></textarea>
          <div class="err"></div>
        </div>
        <div>
          <label class="req" for="city">City</label>
          <input type="text" id="city" name="city">
          <div class="err"></div>
        </div>
        <div>
          <label class="req" for="pin">PIN code</label>
          <input type="text" id="pin" name="pin" maxlength="6" inputmode="numeric">
          <div class="err"></div>
        </div>
      </div>
    </fieldset>

    <fieldset>
      <legend>Academic details</legend>
      <div class="grid">
        <div>
          <label class="req" for="usn">USN / Roll number</label>
          <input type="text" id="usn" name="usn" value="1RF25CS418" style="text-transform:uppercase">
          <div class="hint">Example: 1RF25CS418</div>
          <div class="err"></div>
        </div>
        <div>
          <label class="req" for="course">Course</label>
          <select id="course" name="course">
            <option value="">Select course</option>
            <option>B.E. Computer Science &amp; Engineering</option>
            <option>B.E. Information Science &amp; Engineering</option>
            <option>B.E. Electronics &amp; Communication</option>
            <option>B.E. Mechanical Engineering</option>
            <option>B.E. Civil Engineering</option>
            <option>BCA</option>
            <option>B.Sc</option>
          </select>
          <div class="err"></div>
        </div>
        <div>
          <label class="req" for="year">Year / semester</label>
          <select id="year" name="year">
            <option value="">Select</option>
            <option>1st year – Sem 1</option>
            <option>1st year – Sem 2</option>
            <option>2nd year – Sem 3</option>
            <option>2nd year – Sem 4</option>
          </select>
          <div class="err"></div>
        </div>
        <div>
          <label class="req" for="marks">Previous qualification percentage</label>
          <input type="number" id="marks" name="marks" min="0" max="100" step="0.01">
          <div class="err"></div>
        </div>
        <div class="full">
          <span class="label">Interests</span>
          <div class="inline">
            <label><input type="checkbox" name="interest" value="Sports"> Sports</label>
            <label><input type="checkbox" name="interest" value="Music"> Music</label>
            <label><input type="checkbox" name="interest" value="Coding Club"> Coding club</label>
            <label><input type="checkbox" name="interest" value="NCC/NSS"> NCC / NSS</label>
            <label><input type="checkbox" name="interest" value="Arts"> Arts</label>
          </div>
        </div>
      </div>
    </fieldset>

    <fieldset>
      <legend>Account</legend>
      <div class="grid">
        <div>
          <label class="req" for="pass">Password</label>
          <input type="password" id="pass" name="pass" autocomplete="new-password">
          <div class="hint">At least 8 characters, with a letter and a number</div>
          <div class="err"></div>
        </div>
        <div>
          <label class="req" for="cpass">Confirm password</label>
          <input type="password" id="cpass" name="cpass" autocomplete="new-password">
          <div class="err"></div>
        </div>
        <div class="full">
          <label class="check"><input type="checkbox" id="agree" name="agree">
            I confirm that the details above are correct and I agree to the college rules.</label>
          <div class="err" id="agreeErr"></div>
        </div>
      </div>
    </fieldset>

    <div class="actions">
      <button type="submit" class="primary">Register</button>
      <button type="reset" class="secondary" id="resetBtn">Clear form</button>
    </div>
  </form>

  <div id="result" role="status" aria-live="polite"></div>
</div>

<footer>Made by Vasiya P · 1RF25CS418</footer>

<script>
  const form = document.getElementById('regForm');
  const result = document.getElementById('result');

  function setError(el, msg) {
    const box = el.parentElement.querySelector('.err');
    if (box) box.textContent = msg;
    el.classList.toggle('invalid', !!msg);
  }

  // Each rule returns an error message, or "" when the value is valid
  const rules = {
    fname:  v => /^[A-Za-z ]{2,}$/.test(v) ? "" : "Enter a valid first name (letters only).",
    lname:  v => /^[A-Za-z ]{1,}$/.test(v) ? "" : "Enter a valid last name (letters only).",
    father: v => /^[A-Za-z .]{2,}$/.test(v) ? "" : "Enter a valid name.",
    dob: v => {
      if (!v) return "Select your date of birth.";
      const age = (Date.now() - new Date(v)) / 31557600000;
      return age >= 15 && age <= 60 ? "" : "Age must be between 15 and 60.";
    },
    email:  v => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v) ? "" : "Enter a valid email address.",
    phone:  v => /^[6-9]\d{9}$/.test(v) ? "" : "Enter a 10-digit mobile number starting with 6–9.",
    address:v => v.length >= 10 ? "" : "Enter your full address (at least 10 characters).",
    city:   v => v.length >= 2 ? "" : "Enter your city.",
    pin:    v => /^\d{6}$/.test(v) ? "" : "Enter a 6-digit PIN code.",
    usn:    v => /^[0-9][A-Za-z]{2}\d{2}[A-Za-z]{2}\d{3}$/.test(v) ? "" : "Enter a valid USN, e.g. 1RF25CS418.",
    course: v => v ? "" : "Select a course.",
    year:   v => v ? "" : "Select year / semester.",
    marks:  v => (v !== "" && v >= 0 && v <= 100) ? "" : "Enter a percentage between 0 and 100.",
    pass:   v => /^(?=.*[A-Za-z])(?=.*\d).{8,}$/.test(v) ? "" : "Use 8+ characters with a letter and a number.",
    cpass:  v => v === form.pass.value && v !== "" ? "" : "Passwords do not match."
  };

  // Live validation when leaving a field
  Object.keys(rules).forEach(name => {
    const el = form.elements[name];
    el.addEventListener('blur', () => setError(el, rules[name](el.value.trim())));
    el.addEventListener('input', () => { if (el.classList.contains('invalid')) setError(el, rules[name](el.value.trim())); });
  });

  // Keep numeric-only fields clean
  ['phone', 'pin'].forEach(n =>
    form.elements[n].addEventListener('input', e => e.target.value = e.target.value.replace(/\D/g, '')));

  form.addEventListener('submit', e => {
    e.preventDefault();
    let ok = true, firstBad = null;

    Object.keys(rules).forEach(name => {
      const el = form.elements[name];
      const msg = rules[name](el.value.trim());
      setError(el, msg);
      if (msg) { ok = false; firstBad = firstBad || el; }
    });

    const gender = form.querySelector('input[name=gender]:checked');
    document.getElementById('genderErr').textContent = gender ? "" : "Select a gender.";
    if (!gender) { ok = false; firstBad = firstBad || form.querySelector('input[name=gender]'); }

    const agree = document.getElementById('agree');
    document.getElementById('agreeErr').textContent = agree.checked ? "" : "You must accept to continue.";
    if (!agree.checked) { ok = false; firstBad = firstBad || agree; }

    if (!ok) { firstBad.focus(); result.style.display = 'none'; return; }

    const interests = [...form.querySelectorAll('input[name=interest]:checked')].map(i => i.value).join(', ') || 'None';
    const data = [
      ["Name", form.fname.value.trim() + " " + form.lname.value.trim()],
      ["USN", form.usn.value.trim().toUpperCase()],
      ["Date of birth", form.dob.value],
      ["Gender", gender.value],
      ["Father / guardian", form.father.value.trim()],
      ["Email", form.email.value.trim()],
      ["Mobile", form.phone.value],
      ["Address", form.address.value.trim() + ", " + form.city.value.trim() + " - " + form.pin.value],
      ["Course", form.course.value],
      ["Year / semester", form.year.value],
      ["Previous percentage", form.marks.value + "%"],
      ["Interests", interests]
    ];

    // textContent is used so user input is never interpreted as HTML
    result.innerHTML = "<h2>Registration successful</h2><table></table>";
    const table = result.querySelector('table');
    data.forEach(([k, v]) => {
      const tr = table.insertRow();
      tr.insertCell().textContent = k;
      tr.insertCell().textContent = v;
    });
    result.style.display = 'block';
    result.scrollIntoView({ behavior: 'smooth', block: 'start' });
  });

  form.addEventListener('reset', () => {
    result.style.display = 'none';
    form.querySelectorAll('.err').forEach(e => e.textContent = '');
    form.querySelectorAll('.invalid').forEach(e => e.classList.remove('invalid'));
  });
</script>
</body>
</html>
