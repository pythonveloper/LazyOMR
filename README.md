# LazyOMR

**Open-source OMR that just works.**

![GitHub license](https://shields.io)
![GitHub last commit](https://shields.io)
![GitHub issues](https://shields.io)
![GitHub pull requests](https://shields.io)

<img width="1259" height="619" alt="LazyOMR - Github Banner" src="https://github.com" />

LazyOMR lets you create printable MCQ answer sheets, scan them with a phone camera, and score them offline. It is a privacy-first PWA with no backend, and the core app shell is about 280KB and with OpenCV.js, only about 3.4MB.

## What is LazyOMR?

LazyOMR is a lightweight open-source OMR app for teachers, tutors who need a simple way to generate question sheets, scan filled answers, and keep results on the device.

[![VISIT LazyOMR](https://shields.io)](https://github.io)

## Why LazyOMR?

Most OMR tools are either locked behind paid plans, require a server, or focus on scanning only.
Majority of the open-source OMR solutions are either too complex to set up or made for a specific use case.
LazyOMR is built to fill these gaps: it keeps things as simple as possible, generates answer sheets quickly, supports offline scoring, and uses a fully client-side workflow that remains free and open source.

## Features

- Create printable MCQ answer sheets for up to 50 questions
- Choose A4, Letter (Carta), or Legal (Oficio) as the physical print-paper size
- Scan sheets with the phone camera or upload a photo when needed
- Detect the sheet automatically, then crop, align, and score it on device
- Generate and review exam results entirely offline
- Store exams, settings, and results locally in the browser
- Run as a PWA for a fast mobile-first experience and offline use after installation
- Keep the client footprint small (~280KB/~3.4MB with OpenCV.js)
- No ads, analytics, and backend dependencies

## Inside LazyOMR

<img width="1200" height="686" alt="Screenshots-LazyOMR" src="https://github.com" />

## How to use LazyOMR?

- Visit [LazyOMR](https://github.io) on your smartphone.
- Install it as a PWA (Progressive Web App) for offline use. (optional)
- Tap `Settings` and add the name of your institution/school.
- Go back to `Home` and tap `New Exam`.
- Fill in the exam details and number of questions, then tap `Next`.
- Enter the answers for all the questions and tap `Next`.
- Review the exam details and tap `Generate printable sheet`.
- In the print preview, choose A4, Letter (Carta), or Legal (Oficio).
- Print the sheet/Save as PDF. Keep print scaling at 100% (do not use "Fit to page"). The OMR template keeps its calibrated A4 geometry: on Letter it is uniformly reduced to fit the shorter page, and on Legal it is centered at its original size. This keeps the existing scanner calibration unchanged.
- Close the print preview and tap `Save Exam`.
- After the students have completed the exam, tap `Start scan` on the home screen.
- Select the exam you want to scan and tap `Scan a sheet`.
- **LazyOMR** will ask for camera access if you haven't granted it already.
- Point the camera at the bubble sheet and make sure that the entire sheet is visible in the camera frame.
- Follow the on-screen instructions to complete the scanning process. **LazyOMR** will automatically detect the sheet and capture the image.
- After scanning, **LazyOMR** will process the image and display the results. You can review the scores and tap `Confirm`.
- Type the name and/or index number of the student and tap `Save result`.
- Tap either `Scan next` or `End of scan` to finish scanning the exam.
- After scanning all the sheets, you will be presented with the overall results. You can view the scores and tap `Export CSV` to download the results as a CSV file.

> [!WARNING]
>
> - Ensure good lighting when scanning bubble sheets for optimal results.
> - Make sure the entire bubble sheet is within the camera frame and clearly visible.
> - Avoid shadows or glare on the bubble sheet that might affect scanning accuracy.
> - Inform students to fill in the bubbles completely and accurately for better recognition.
> - You can adjust the scanning settings in the `Settings` menu to improve accuracy.
> - Smudges, creases, or damage to the bubble sheet may affect scanning accuracy.

## Reading the results

The scanned bubble sheet will have boxes around the detected bubbles. Each color means a different detection result.

<img width="885" height="436" alt="Colors-Legend-LazyOMR" src="https://github.com" />

## Limitations

- Supports only MCQs with a single correct answer per question.
- Name/Index number fields are entered manually on sheets
- The OMR artwork uses an A4-calibrated recognition layout. Letter and Legal are supported as physical print-paper choices by placing that calibrated artwork proportionally on the selected sheet.
- May have difficulty with low-contrast or faded bubbles.
- Image quality and lighting conditions matter.
- Not suitable for high-stakes exams or professional OMR applications.

LazyOMR is designed for small-scale educational use, and it does not handle every edge case. You have to ensure that the bubble sheets are printed clearly, filled in correctly by the students.

## Contributing

You can contribute in many ways:

- Report bugs or suggest improvements
- Improve design, accessibility, or performance

**Got an idea? Found a bug?** Feel free to [open an issue](https://github.com) or submit a pull request.

**How to contribute:**

1. Fork the repository
2. Make your changes
3. Submit a pull request

It's that easy! If you're not sure how, check out GitHub's guide: [How to create a pull request in GitHub](https://opensource.com).

## Support the Project

Love LazyOMR? Support the original creator **Dilshan-H**:

<a href="https://buymeacoffee.com" target="_blank"><img src="https://buymeacoffee.com" alt="Buy Me A Coffee" height="41" width="174"></a>

If you find this modified version helpful, please consider starring the repository on GitHub! ⭐

[![Static Badge](https://shields.io)](https://github.com)

It helps others discover the project and motivates continued development :)

## License

**The MIT License**

This program is free software: you can redistribute it and/or modify it under the terms of the MIT License. See the [LICENSE](LICENSE) file for more details. Attribution is required by leaving the author name and license info intact.

## Disclaimer

LazyOMR is provided "as is" without any warranties. The author is not responsible for any issues, damages, or losses that may arise from using this software. Use it at your own risk.
Please ensure that you comply with any applicable laws and regulations when using LazyOMR, especially in educational or professional settings.
It is the user's responsibility to ensure that the results obtained from LazyOMR are accurate and reliable for their intended purpose.

## Original Project and Modifications

This project is based on [LazyOMR](https://github.com), originally created by **Dilshan-H** and distributed under the MIT License.

### Modifications by Edgar Díaz

- Added support for A4, Letter, and Legal paper sizes.
- Integrated a local copy of OpenCV.js for offline operation.
- Updated the service worker to cache application resources for offline use.

The original MIT License and copyright notice are retained. These modifications are distributed under the same MIT License.
