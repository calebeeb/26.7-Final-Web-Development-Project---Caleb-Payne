# Caleb Payne — Final Web Development Project (revision 2)

## Update your existing GitHub Pages website

Repository: https://github.com/calebeeb/26.7-Final-Web-Development-Project---Caleb-Payne
Website: https://calebeeb.github.io/26.7-Final-Web-Development-Project---Caleb-Payne/

1. Extract the ZIP. All site files are directly in the ZIP root; no nested folders are required.
2. Open your existing repository, select the branch that GitHub Pages publishes (usually main), and navigate to the publishing root (usually the repository root).
3. Select **Add file > Upload files**. Select every extracted file (not the ZIP and not the containing folder). Commit changes. Existing files with the same names will be updated. The `.nojekyll` file is optional for this static website; upload it if visible.
4. Remove the old `projects.html` file in the publishing location (open it, choose Delete file from the file menu, then commit). Old `css/` and `images/` folders are no longer referenced; you may leave them until you confirm the revised site works. Do not delete the new root-level CSS and image files.
5. Verify that `index.html`, `resume.html`, `contact.html`, `scratch.html`, `app.html`, `bootstrap.css`, `portfolio.css`, `scratch.css`, `favicon.svg`, `nice_photo_of_me.jpg`, `daily_bugle_lego.jpg`, and `family_picture.jpg` are all in the same published directory. Ensure capitalization matches exactly.
6. Check Settings > Pages to confirm that the publishing branch and folder match where you uploaded these files. When GitHub reports deployment success, open the website and refresh with Ctrl+F5. Do not create a new repository.

## Page relationships (undergraduate assignment)

- All five pages link directly to Home, Résumé, Contact, LEGO and Movie Mystery.
- Home, résumé and contact: supplied Bootstrap CSS plus custom `portfolio.css` (Custom CSS 1).
- LEGO scratch page: independent HTML, custom `scratch.css` (Custom CSS 2), no Bootstrap. Includes nested ordered/unordered lists, local images, anchors, custom background, font family/color and multiple styled divs, YouTube embed and interactive Tableau embeds. Links back to professional pages and to the app.
- Movie Mystery: single HTML file with inline CSS and JavaScript. Links back to the scratch and professional pages. Original game functionality is preserved.
- HTML résumé is a professional page. The separate graduate career page is not included because the user is an undergraduate.

## Tableau dashboard

The Well Played detail explorer is the default, based on Denver Data Design's documented interactive detail sheet and filters. A second dashboard, LEGO Sets by Brian Moore, can be selected from the same live embed area. Both are external Tableau Public views; no screenshot substitutes for either visualization.

- Fit to width: shows the 1600px canvas scaled to the available space.
- Full size / scroll: native-size 1600px canvas with horizontal scrollbar and left/right controls.
- Extra-wide / scroll: 2200px canvas for larger fixed-size dashboard layouts.
- Open full dashboard: opens the selected visualization on Tableau Public if more room is needed.

On mobile, full-size scroll mode is the default for readability. The actual remote dashboard's published layout and functionality are controlled by its author. If a dashboard fails to load, switch to the alternate and test it.

Sources:
- https://denverdatadesign.com/projects/lego-data-analytics/
- https://public.tableau.com/app/profile/amy3466/viz/Lego_Well_Played/Details
- https://public.tableau.com/app/profile/brian.moore7221/viz/LEGOSets/LegoClassicBox-Front

## Verification results and final submission check

Offline checks: 62 local file/anchor references passed; every page has links to all five pages; no projects.html references remain; all images and CSS files are present. All five pages rendered without page-level horizontal overflow at 1440, 390 and 320px (15 Chromium rendering checks with locally inlined test assets). Tested Tableau outer-frame fit, full-size overflow, right scroll and dashboard selection with external content blocked. The new assets are external CSS and local images in the actual deliverable, not inlined test assets. Browser network restrictions prevented testing the real GitHub deployment or the actual remote Tableau/YouTube content.

After deployment:
- [ ] Home displays navy design and portrait.
- [ ] All five navigation links work on all pages.
- [ ] Résumé contains correct personal and employment information.
- [ ] Scratch page includes both photos, working anchors, nested list, independent CSS.
- [ ] Play embedded YouTube video.
- [ ] Interact with the embedded Tableau dashboard; select marks/filters and check both sides using sizing controls. Test alternate dashboard as well.
- [ ] Play Movie Mystery and verify score persistence.
- [ ] Test email and LinkedIn links.
- [ ] Delete old Projects page and verify no navigation points to it.
- [ ] Submit the requested live URLs (not repository URLs or ZIP files).

Professional website: https://calebeeb.github.io/26.7-Final-Web-Development-Project---Caleb-Payne/index.html
Scratch page: https://calebeeb.github.io/26.7-Final-Web-Development-Project---Caleb-Payne/scratch.html
App: https://calebeeb.github.io/26.7-Final-Web-Development-Project---Caleb-Payne/app.html

Privacy reminder: GitHub Pages is public. Your family photo is visible on the LEGO page and your email/LinkedIn appear on professional pages, as requested. Verify résumé claims before publishing.
