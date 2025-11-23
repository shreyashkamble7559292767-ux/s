/* Minimal JS to power interactions:
   - Smooth scroll
   - Contact form (simple client-side confirm, send via mailto)
   - Small UI helpers
*/

document.addEventListener('DOMContentLoaded', function () {
  // Smooth scroll for internal links
  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', function (e) {
      const targetId = this.getAttribute('href').substring(1);
      if (targetId) {
        e.preventDefault();
        const el = document.getElementById(targetId);
        if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    });
  });
});

// Contact form handler: builds a mailto so buyer can send directly
function submitForm(e) {
  e.preventDefault();
  const name = document.getElementById('name').value.trim();
  const company = document.getElementById('company').value.trim();
  const product = document.getElementById('product').value.trim();
  const quantity = document.getElementById('quantity').value.trim();
  const country = document.getElementById('country').value.trim();
  const email = document.getElementById('email').value.trim();
  const message = document.getElementById('message').value.trim();

  if (!name || !product || !quantity || !country || !email) {
    document.getElementById('formNote').textContent = 'Please fill required fields.';
    return false;
  }

  // Compose email body
  const to = 'shreyashkamble1020@gmail.com';
  const subject = encodeURIComponent(`Export Inquiry from ${name} — ${product}`);
  const bodyLines = [
    `Name: ${name}`,
    company ? `Company: ${company}` : '',
    `Product: ${product}`,
    `Quantity: ${quantity}`,
    `Destination Country: ${country}`,
    `Contact: ${email}`,
    message ? `Message: ${message}` : '',
    '',
    'Please reply with price, packaging options and shipping time.'
  ];
  const body = encodeURIComponent(bodyLines.filter(Boolean).join('\n'));

  // open mail client
  window.location.href = `mailto:${to}?subject=${subject}&body=${body}`;

  // show temporary note
  const note = document.getElementById('formNote');
  note.textContent = 'Opening your mail client to send the inquiry — please complete and send the email.';
  setTimeout(()=>note.textContent='',5000);

  return false;
}