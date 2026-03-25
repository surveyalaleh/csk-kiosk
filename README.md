# Christine Sun Kim Survey Kiosk

This folder is ready to upload to a GitHub Pages repository.

## Files
- `index.html` — home screen that displays `CSK_survey.png`; tapping anywhere opens the survey page.
- `survey.html` — embedded SurveyMonkey page with a back button.
- `CSK_survey.png` — the home screen image.

## How to use on GitHub Pages
1. Create a GitHub repository, or open the one you want to use.
2. Upload all three files to the root of the repository.
3. Turn on **GitHub Pages** in the repository settings.
4. Set the source to the branch/folder where these files live.
5. Open the Pages URL on the kiosk iPad.

## Notes
- The home page is full-screen and uses the provided image as the tap target.
- The survey page includes a bottom back button styled to match the black / white / orange campaign palette.
- If you want the orange adjusted to match the campaign even more closely, update `--csk-orange` in both HTML files.
