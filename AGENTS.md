# Markdown

Keep native AppKit and `NSDocument` behavior on macOS 26+. Preserve opening, editing, search, preview, autosave, version history and restoration for `.md` and `.markdown` files.

- Check [document and launch tests](Markdown/Tests/) and exercise affected flows using temporary copies. Verify a save and reopen round trip and confirm that cancellation or a failed write leaves the source intact.
- For rendering changes check the editor, [Quick Look extension](MarkdownQuickLookPreview/) and affected [PDF or EPUB exports](Markdown/Export/). Verify the output opens and report unavailable dependencies such as Pandoc.
- [The run script](script/build_and_run.sh) terminates all processes named Markdown. Avoid it when a personal session might be open. Use an isolated launch and protect existing documents and windows.
