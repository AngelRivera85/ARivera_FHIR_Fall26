# I Love Me

I Love Me is a patient facing SMART on FHIR app hosted on GitHub Pages. It displays a patient summary from the SMART Health IT R4 sandbox and lets the patient choose sections to include in a SMART Health Link.

## What you can do

- Select **Sign in** on the home page to open the SMART sandbox patient sign-in experience. After approval, the app returns to the summary.
- View your name, birth date, sex and age. The name initially shows the first initial and last name, and the birth date shows the month and year. Select either to reveal the full value, then select it again to hide it.
- Expand **Medical History**, **Allergies**, **Medications**, **Immunizations** and **Results** individually. **Expand all** opens all sections. Entries are listed alphabetically.
- Select the photo square after signing in to choose a JPEG, PNG or WebP image. The app shows a preview and offers **Remove photo**. The selected photo is kept for the current page session and included in the shared Patient resource when a link is created.
- Select **Create health link** to generate a link and QR code. Only sections that are expanded at that moment are included. The Patient resource is always included, with the full name and birth date available in the source record.
- Select **Sign out** to return to the home page.

The home page also includes a **Health check** link for checking that the static site is available. Empty sections currently display **No information available**. This message can also appear if a section search fails.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Home page, patient summary, photo selection and Health Link creation |
| `launch.html` | Starts the patient sign-in experience |
| `health.html` | Static hosting check |
| `.nojekyll` | Tells GitHub Pages to serve the static files directly |
| `README.md` | Project documentation |

## Data and sharing

The app reads the signed-in Patient and searches for Condition, AllergyIntolerance, MedicationRequest, Immunization and Observation resources for that patient. It requests up to 20 entries per section. It assembles a patient summary in the browser without changing the source patient record.

Creating a Health Link sends the encrypted summary to the public [SHL demo service](https://api.vaxx.link). The app displays a link and QR code that can be opened in the [SMART Health Link viewer](https://viewer.tcpdev.org/). The link can provide access to the shared information. Review the expanded sections and photo before creating it, and share it only with the intended recipient. Use sandbox data for this demo.

## Run on GitHub Pages

The app uses static HTML, CSS and JavaScript. There is no build step or backend.

1. Keep the project files at the repository root.
2. In GitHub, open **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch**, then select `main` and `/(root)`. Save and wait for the Pages deployment.
4. Open the [I Love Me home page](https://angelrivera85.github.io/ARivera_FHIR_Fall26/). Use **Sign in** to start, or **Health check** to check hosting.

The app loads the FHIR client and QR code library from jsDelivr. Health Link creation also uses the public demo service and requires a browser connection to those services.

## Quick walkthrough

1. Open the home page and select **Sign in**.
2. Choose a sandbox patient and approve the app launch.
3. Confirm the patient summary appears. Open each section and review its entries.
4. Select the name and birth date to reveal their full values, then select them again to hide them.
5. Optionally choose a photo. Expand only the sections you want to share and select **Create health link**.
6. Scan the QR code or copy the link to the viewer. Confirm the intended sections appear.
7. Select **Sign out** to return home.

## References

- [SMART Health IT sandbox](https://launch.smarthealthit.org/)
- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [GitHub Pages publishing](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
