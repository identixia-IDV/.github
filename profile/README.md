<div align="center">
  <a href="https://identixia.com"><img src="https://raw.githubusercontent.com/identixia-IDV/.github/main/profile/assets/identixia.png" alt="Identixia" width="300" /></a>
  <h1>Face recognition and identity verification</h1>
  <p>Verify a selfie, check liveness and read identity documents on your own devices or servers.</p>
  <p><a href="https://docs.identixia.com/"><strong>Documentation</strong></a> &nbsp; · &nbsp; <a href="https://github.com/identixia-IDV/identixia-face-samples"><strong>Sample apps</strong></a> &nbsp; · &nbsp; <a href="https://github.com/identixia-IDV/identixia-face-samples/releases/latest"><strong>Downloads</strong></a> &nbsp; · &nbsp; <a href="mailto:contact@identixia.com"><strong>Request a license</strong></a></p>
</div>

## <img src="https://api.iconify.design/lucide/rocket.svg?color=%230F9F95" width="23" height="23" alt="" /> Try FaceSDK

Follow the [HTTP quick start](https://docs.identixia.com/facesdk/index/quick-start) to run the Full sample locally, detect a face and compare a selfie with an ID portrait. For an on-device app, choose your platform below.

| Target | Integration guides | SDK repositories |
| --- | --- | --- |
| Server | [REST API](https://docs.identixia.com/facesdk/products/service-full) | [Python](https://github.com/identixia-IDV/identixia-facesdk-python) · [Node.js](https://github.com/identixia-IDV/identixia-facesdk-node) · [Java](https://github.com/identixia-IDV/identixia-facesdk-java) · [Go](https://github.com/identixia-IDV/facesdk-go) · [PHP](https://github.com/identixia-IDV/identixia-facesdk-php) |
| Native mobile | [Android](https://docs.identixia.com/facesdk/products/android) · [iOS](https://docs.identixia.com/facesdk/products/ios) | [Android](https://github.com/identixia-IDV/identixia-face-android) · [Apple](https://github.com/identixia-IDV/identixia-face-apple) |
| Cross-platform | [Flutter](https://docs.identixia.com/facesdk/products/flutter) · [React Native](https://docs.identixia.com/facesdk/products/react-native) · [.NET MAUI](https://docs.identixia.com/facesdk/products/maui) | [Flutter](https://github.com/identixia-IDV/identixia-face-flutter) · [React Native](https://github.com/identixia-IDV/identixia-face-react-native) · [.NET](https://github.com/identixia-IDV/identixia-face-dotnet) |
| Hybrid mobile | [Capacitor](https://docs.identixia.com/facesdk/products/capacitor) · [Ionic](https://docs.identixia.com/facesdk/products/ionic) | [Capacitor plugin](https://github.com/identixia-IDV/identixia-face-capacitor) |
| Browser | [WebAssembly](https://docs.identixia.com/facesdk/products/wasm) | [Web SDK](https://github.com/identixia-IDV/identixia-face-web) |
| Desktop | [Windows, Linux and macOS](https://docs.identixia.com/facesdk/products/desktop) · [Native macOS](https://docs.identixia.com/facesdk/products/macos) | [Desktop samples](https://github.com/identixia-IDV/identixia-face-samples/tree/main/desktop) |

**FaceSDK 2.0.4** · [Download project bundles](https://github.com/identixia-IDV/identixia-face-samples/releases/tag/v2.0.4) · [Compare editions](https://docs.identixia.com/facesdk/face-sdk/editions) · [API reference](https://docs.identixia.com/facesdk/index-reference) · [Request and response examples](https://docs.identixia.com/facesdk/api/index)

Project bundles include SDK files and models. The server sample also needs both companion model archives. If you clone the source, follow the [setup guide](https://docs.identixia.com/facesdk/index/downloads) to restore dependencies. Both paths require a license and matching grant.

## <img src="https://api.iconify.design/lucide/scan-face.svg?color=%230F9F95" width="23" height="23" alt="" /> Choose a verification workflow

| Task | What to use |
| --- | --- |
| Compare a selfie with a portrait or search an enrolled gallery | [Face recognition](https://docs.identixia.com/facesdk/face-sdk/recognition) supports 1:1 verification and 1:N identification. |
| Check a live camera capture | [Liveness detection](https://docs.identixia.com/facesdk/face-sdk/liveness) supports passive checks and interactive challenges. Choose Full to combine liveness with face matching. |
| Read a passport, ID card or driving license | [Document SDK](https://docs.identixia.com/document-sdk/id-document-sdk) extracts printed text, machine-readable zones and barcodes from supported documents. [Document liveness](https://docs.identixia.com/document-sdk/id-document-sdk/liveness) checks for presentation attacks. |
| Coordinate an onboarding session | [Self-hosted IDV](https://docs.identixia.com/identity-verification-idv/idv) connects capture apps, document and face checks, review queues and backend webhooks. |

## <img src="https://api.iconify.design/lucide/messages-square.svg?color=%230F9F95" width="23" height="23" alt="" /> Evaluation and support

[Email Identixia](mailto:contact@identixia.com) with your target platform, deployment environment and required features. For document coverage, include the countries and document types you need. Keep license files, tokens, biometric data and identity documents out of public issues.

[Website](https://identixia.com) · [Production deployment](https://docs.identixia.com/facesdk/deployment) · [Troubleshooting](https://docs.identixia.com/facesdk/faq) · [Integration support](https://github.com/identixia-IDV/.github/blob/main/SUPPORT.md) · [Report a security issue privately](https://github.com/identixia-IDV/.github/blob/main/SECURITY.md)
