# Zijian

[Download Zijian 1.10.0 for Android](https://github.com/brunomaletta/chinese-flashcards/releases/download/reader-v1.10.0/Zijian.apk)

Zijian installs over Boya Reader. On a Galaxy S25, open **Zijian → Reader & settings** and choose it as the digital assistant. In Settings → Advanced features → Side button, set Long press to Digital assistant. Hold the side button over a Chinese page to highlight its words. Tap a highlighted word to see its pinyin and meaning or choose **Add to Ginkgo**. Tap **Pinyin** or **English** to apply that mode across the screen. Tap the active button again to return to highlighted Chinese. Pinyin uses a consistent font size within a line and places each syllable where its Chinese character was. A faint square marks each character’s position. Tap any syllable to open its word. English replaces the Chinese lines in place. English wraps within the available space in each column. If a title still cannot fit at a readable size, tap **Full text ↗** after turning **Live** off. Pinch to zoom and drag to pan. To translate a passage, hold the first word, drag to the last word, and release. Pinyin appears above each Chinese character and English underneath, in the box beside the toolbar. Hold and drag **Zijian** to move the toolbar. It remembers the position you choose. English works offline after the initial language model download.

Tap a highlighted word or a pinyin syllable on a captured screen to see its reading and definition above it. Near the top edge the popup opens below. It follows the word during zoom and pan. Use **Open dictionary page** for the full entry or **Add to Ginkgo** to save it. Tap outside the popup to dismiss it. Long-press passage results still open beside the toolbar.

## Reading & translation

Open **Reader & settings → Reading & translation** to change engines. PaddleOCR v6 Small is built in and runs offline. It reads camera images, screenshots and settled Live pages. If it finds no Chinese, Zijian tries ML Kit. You can also select ML Kit directly.

**Fast** uses Google’s on-device translation. **Enhanced** shows the first translation, then replaces each phrase with Tencent HY-MT as it finishes. In Live, scrolling cancels work for the old page. The reader keeps recent results in memory. Check names, numbers and discounts against the original.

To turn on Enhanced, tap **Download & enable Enhanced**. Keep this screen open while Zijian downloads the 1.13 GB model from ModelScope, verifies it and enables Enhanced automatically. Use Wi-Fi and allow about 1.2 GB of free space. You can pause and resume. See **Model terms & licenses** for the terms. The installed model can translate offline even if Google's pack is unavailable.

If you already have HY-MT1.5-1.8B-Q4_K_M.gguf, you can choose **Import existing .gguf** instead. Zijian checks it offline. If parts are missing or damaged, **Repair & enable** shows how much still needs downloading. The file in Downloads remains untouched. Once you see **Enhanced · Selected**, you can delete the original download.

## Reading a photo

Take a photo from the dictionary camera. PaddleOCR follows tilted lines on a book page. Tap **Pinyin** to replace recognized characters with their readings, or **English** to translate the whole picture in place. Tap the active button again for the original Chinese. Both readers use the translation mode selected in **Reading & translation**.

Tap a word or syllable for its definition, **Open dictionary page** or **Add to Ginkgo**. Tap an English sentence to see the full translation and choose a Chinese word. Hold and drag across words for a passage. Pinch to zoom, drag to pan, or hold **Zijian** to move the bar. The photo and screen readers remember their bar positions separately.

English wraps to the visible part of a photo when you finish zooming or panning. On tilted pages, Zijian uses the character height and spacing between lines to fit each translation. If a label is too small, tap **↗** to read the whole sentence. Enhanced keeps the first English translation if the later result still contains Chinese characters.

The camera bar has **↻** in the Live button’s position. Rotate to rescan the same photo, or tap **Retake** to take a new one. Use **×** to exit.

## Offline dictionary

Tap the **Radical** row under **Writing & radicals** to browse characters that share the selected character’s primary dictionary radical. For a word like 你好, select 你 or 好 first. Tap any result for its full dictionary entry. Back takes you to the same place in the list.

Each radical page shows the base character, its reading, and short meanings in Chinese and English. A separate row shows a common name for the indicated shape, such as **氵 三点水** (*sān diǎn shuǐ*) under **水** (*shuǐ*, water). Where there is no common name in Zijian’s list, **Index name** shows the dictionary label ending in 部 (*bù*).

On the dictionary home screen, clear the search and choose **All → Browse radicals**. Find any of the 214 groups by character, shape, Chinese name, pinyin or meaning. Try 海, 氵, 三点水, `san dian shui`, `san1dian3shui3` or `water`. Choose **All strokes** to filter by the total stroke count of a character. All radical lookups work offline.

To compare similar shapes, search for **阝**. Zijian distinguishes the left side of 院 (左耳旁, 阜) from the right side of 都 (右耳旁, 邑). It also separates 月 in the moon group from the 月 shape in the flesh group, as in 脚. For more on these forms, see the [Chinese textbook’s component chart](https://www.11chinese.com/uploads/textbook/zhongwen-2.pdf#page=113) and the [Beijing Language and Writing Committee’s explanation of 月](https://jw.beijing.gov.cn/language/ywsh/201704/t20170413_1056752.html).

On a single character’s page, tap **Words with 学** (or the character you opened) to see words that contain it. **All** includes the character anywhere in a word, including the middle of 留学生. Choose **Starts with** for words like 学习 or **Ends with** for words like 大学. Tap any result for its full entry. Back returns to the same place in the list.

Tap the **pen** beside the camera to search by handwriting. Draw one Chinese character, then tap a suggestion to insert it at the cursor. Swipe the suggestions sideways for more choices. Draw another character to build a word like 你好. You can open results while the pad is visible.

**Undo** removes one stroke, **Clear** erases the drawing, and **Delete** edits the search field. Tap **Done** to close the pad or the keyboard icon to resume typing. Recognition works offline with 9,431 written forms for 7,315 dictionary characters. Separate strokes help with ambiguous shapes.

Zijian opens in the dictionary. Results use simplified characters and highlight the text you searched for. Search with simplified or traditional characters, English, or Pinyin. Searching for **覚**, **覺**, or **觉** shows both Chinese readings of **觉** and words containing it. For example, **学习**, **學習**, **study**, **xuéxí**, **xuexi**, and **xue2xi2** all find the entry for “to learn.” Each entry shows its pronunciation, meanings, available alternate readings, and measure words where provided. Each reading includes two examples. These can be sentences, dictionary phrases, or labeled reading exercises. Tap a character in the headword or a word in an example to see its definition anchored to the text. Tap **Open dictionary page** for the full entry. English searches highlight matching terms in definitions and prioritize primary meanings. The English sentence highlights the headword’s equivalent. Tapping another word in the Chinese sentence moves the highlight to its English equivalent where available. Tap ⓘ beside an example for its source. Open the camera from the search field and press the shutter. Tap a highlighted word on the full-screen photo to see its pinyin and English meaning beside the word. Tap **Open dictionary page** for its full entry. Pinch to zoom or drag the enlarged photo to read smaller print. Under **Writing & radicals** in a dictionary entry, select a character to see its radical, English radical name, and numbered stroke sequence where available. Photo recognition and dictionary lookup work offline.

Choose **System**, **Light**, or **Dark** under **Reader & settings → Theme**. Ginkgo uses the same palette and has the same choices under **Settings → Appearance → Theme**. Each app remembers its own setting.

On a captured screen, tap a Chinese word and choose **Open dictionary page**. **Add to Ginkgo** opens the deck and card picker with the selected reading. When you arrive from the overlay, it also carries the original sentence.

## Live reading

Hold the side button to open Zijian and tap **Live**. Android asks for screen sharing once each time you start a session. If prompted, allow Zijian to appear on top. You can also open **Start Live reading** from the app. Choose **Pinyin** or **English**, then scroll, type, or tap in the app you are reading. When you pause, Zijian reads the new text. If the page changes on its own, Zijian holds the image you were reading, including when a banner pauses between slides. The toolbar and its red Live indicator stay visible during this automatic hold. Your first swipe scrolls the app underneath and the translation refreshes when scrolling settles. With Zijian selected as the digital assistant, the held image covers the animation completely. English needs its language model on the first use.

The **Live** button shows a solid red dot while Live is on and a hollow gray ring when you turn it off. Tap **Live** once to hold the page for zooming, looking up words, or selecting a passage. Tap it again to resume. When you send a word to Ginkgo, reading pauses while you choose your cards. Tap **Live** when you are ready to resume. Drag **Zijian** to move the toolbar. It keeps its position and width as you toggle Live. Pinyin and English cover the original Chinese strokes. The **×** button and the system screen-sharing control both end the session. Captured images are processed on the device and kept in memory.

After installing this version, open **Zijian → Reader & settings → Check for updates**. When an update is available, tap **Update**. Android downloads it and asks you to confirm installation. The first time, allow Zijian to install apps if Android asks.

## Ginkgo flashcards

[Download Ginkgo 1.7.0 for Android](https://github.com/brunomaletta/chinese-flashcards/releases/download/flashcards-v1.7.0/Ginkgo.apk)

When you tap **Add to Ginkgo** in Zijian, Ginkgo opens. Choose a deck, then select the flashcards that should receive the word and its sentence, or create a new card. To keep up with your Boya course, open Ginkgo settings and tap **Add next class**. If you need to set your starting range, choose **Add flashcards → Boya** first. The included course goes through Class 30.
