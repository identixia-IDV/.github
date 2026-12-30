# Publishing and discoverability

## Publish the organization profile

1. Update the organization overview in `profile/README.md`. The root README describes this repository.
2. Check each guide against the [published page index](https://docs.identixia.com/llms.txt). Confirm that repositories and release assets are accessible while signed out.
3. Keep the logo in `profile/assets/identixia.png`. Check its raw URL when the default branch changes.
4. Open the organization's Overview page while signed out. Check the logo, tables, calls to action, and platform links on desktop and mobile.
5. Verify each linked product repository is public and contains a usable release or sample. Remove links to unpublished products until they are ready.

GitHub displays `profile/README.md` on the organization overview. The root README explains this repository. See [GitHub's organization profile documentation](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile).

Default community files apply where a repository has no corresponding local file. Repositories with their own issue templates or template configuration override the entire default issue-template set. See [GitHub's default community files documentation](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

## Suggested organization settings

Set these in GitHub; adding this document does not change account settings.

- **Display name:** Identixia | Identity Verification & Biometric AI
- **Description:** Face recognition, liveness detection, ID document OCR, and self-hosted identity verification SDKs for mobile, desktop, and server applications.
- **Website:** https://identixia.com
- **Public email:** contact@identixia.com
- **Avatar:** use the approved Identixia brand mark. GitHub controls its browser favicon; a profile README cannot replace it.
- **.github repository description:** Identixia identity verification and biometric AI: product guides, SDK integrations, documentation, and support.
- **.github repository website:** https://identixia.com

## Suggested pinned repositories

Pin public, maintained repositories with complete setup instructions, demos, and downloadable runtimes. A balanced six-repository starting selection is:

1. `identixia-face-samples`
2. `identixia-face-android`
3. `identixia-face-apple`
4. `identixia-face-web`
5. `identixia-face-flutter`
6. `identixia-facesdk-python`

Review this selection as customer demand and published products change.

## Repository descriptions and topics

Use accurate, specific descriptions on each product repository. Suggested patterns:

| Product | Description pattern | Relevant topics |
| --- | --- | --- |
| Combined face SDK | Face recognition and passive liveness detection for PLATFORM. Identixia SDK sample for biometric identity verification. | `face-recognition`, `face-verification`, `liveness-detection`, `biometrics` |
| Face liveness | Passive face liveness and deepfake detection for PLATFORM. Identixia anti-spoofing SDK and integration sample. | `liveness-detection`, `anti-spoofing`, `deepfake-detection`, `presentation-attack-detection` |
| Document SDK | ID document OCR and authenticity checks for PLATFORM. Identixia passport, identity card, MRZ, and barcode integration sample. | `document-verification`, `document-recognition`, `ocr`, `mrz`, `identity-verification` |
| IDV platform | Self-hosted identity verification with document and selfie capture, verification sessions, reviews, and webhook integration. | `identity-verification`, `kyc`, `self-hosted`, `digital-onboarding` |

Replace PLATFORM with the actual target. Add applicable platform topics such as `android`, `ios`, `flutter`, `react-native`, or `docker`, and the brand topic `identixia`. Only use topics and capability claims that match the repository's actual build.

## Search visibility and customer trust

The profile uses descriptive headings, readable product explanations, searchable capability names, and direct links. These help customers understand and discover the products; search rankings and indexing are not guaranteed. GitHub controls the page's HTML metadata, so this README is not a place to add SEO meta tags or structured-data scripts.

- Keep the organization name, website, and contact details consistent across GitHub and the company website.
- Link to the organization from the company website and documentation.
- Keep meaningful product text in Markdown, rather than only inside images.
- Maintain useful READMEs, real samples, release notes, and relevant topics in each public product repository.
- Publish benchmark or certification claims only with a public report that identifies the evaluated product and version. This profile intentionally makes no unverified accuracy, certification, customer-count, or pricing claims.
- Review links, runtime availability, supported platforms, and contact details with each product release.

## Content provenance and link review

Check the [live documentation](https://docs.identixia.com/) and [sample releases](https://github.com/identixia-IDV/identixia-face-samples/releases) before changing feature or version claims. The logo comes from the Identixia documentation assets. Section icons use Lucide through Iconify. Keep the headings readable without the images.
