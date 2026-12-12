# CarServiceHistory

Browser-based service history for multiple vehicles. Open `index.html` directly; vehicle details, owner records, and vehicle photos are stored in the browser. Export a backup regularly to move browser data between devices.

The included Citroën record only contains a partial VIN. Add the complete 17-character VIN under **Vozidla** before editing or deleting records, or before removing a vehicle; confirmations require typing the VIN manually.

The interface stays in Czech. The description display can switch between Czech descriptions and each entry's original language; German source entries are shown in German, while Czech entries remain Czech in either mode.

History cards show the recorded price when available. Prices can be entered in European currencies and sorted ascending or descending after conversion to CZK using the ECB daily reference rate for the service date (the last available rate is used on non-working days). Non-CZK price sorting requires an internet connection. Entries without prices appear last.

Add or replace a JPG, PNG, or WebP photo for each vehicle (up to 10 MB), or remove it to use the built-in car illustration. Photos appear in the vehicle list and, on larger screens, alongside the active vehicle's intervals, history, and service-entry form. Vehicles can be archived and later restored; permanently deleting an archived vehicle requires its VIN.

Owner names, registration plates, ownership periods, addresses, dates of birth, and contact details can be edited per vehicle. These personal details are stored unencrypted in browser storage and in JSON backups; protect access to the device and backup files.

New service PDFs, vehicle-document scans (PDF, JPG, PNG, or WebP, such as COC or Zulassungsbescheinigung), and PDF reports are encrypted in the browser with AES-GCM before being committed to `data/vehicle-documents/` in this repository. Since this repository is public, only ciphertext and random filenames are uploaded. In **Dokumenty**, connect with a GitHub fine-grained personal access token limited to this repository with **Contents: Read and write**, and choose a strong encryption passphrase of at least 12 characters. The token and passphrase are kept only in the current page session and are never saved. The passphrase is not recoverable: keep it safe, or encrypted documents cannot be read. Anyone with the token can write to the repository, so revoke it when no longer needed. Deleting a document commits its removal from the current tree, but GitHub retains the old encrypted version in commit history. Existing PDFs saved before this feature remain in browser storage; newly uploaded PDFs are stored in GitHub.
