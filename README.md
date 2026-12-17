# Unclass for Claude

Draft and revise language lessons in your Unclass school with Claude. This plugin pairs the existing Unclass MCP connector with a lesson-authoring skill: plan a lesson together, review its pages before saving, and open the saved draft in Unclass.

You need an active Unclass teacher account and a Claude account with access to plugins and remote connectors. Availability depends on your Claude plan and workspace settings.

## Connect and use

1. Add the plugin in Claude from the plugin directory, or upload a release zip through **Customize → Plugins → Add → Upload plugin**.
2. Open the plugin's **Connectors** tab, add or connect Unclass, and sign in through Unclass's OAuth screen. Claude and Claude Code use automatic OAuth discovery; leave optional client ID and secret fields blank.
3. Check the teacher, school, and requested permissions before approving. Read access supports browsing and review; write access is needed to save.
4. Ask Claude to list your courses, then select the course you want to work in.

The plugin uses the same server URL as the [published Unclass connector](https://claude.ai/directory/connectors/unclass-mcp), so an existing connection can be reused rather than exposing duplicate tools. Adding the plugin alone does not authorize access or change lessons.

### Example prompts

- “List my Unclass courses with their IDs. Do not change anything.”
- “In the course I select, create a draft 45-minute A2 Spanish lesson about ordering food, with a dialogue, vocabulary, and gap-fill exercises. Show me the plan first.”
- “Turn this handout into a lesson for my selected course. Show the complete preview, including where its images would go, before saving.”
- “Read lesson ID 456 in course ID 123 and suggest three improvements without saving changes.”
- “Shorten text section ID 789 on page ID 321 in lesson ID 456, course ID 123, for an A2 learner. Leave everything else unchanged.”

### What happens before a save

- **From scratch:** Claude reads a named reference lesson or samples ready lessons in your course. If there are only drafts, you choose whether to use one. Approve the plan and page breaks, then review each page's actual content in turn. Nothing is saved until you approve every page.
- **From a document or website:** Claude preserves the source order and shows one complete preview instead. Approve the current preview before it saves anything. Reusing source images also needs your approval of the images and their positions, and confirmation that you have permission to use them.
- **Targeted edits:** Ask for a specific change without repeating the new-lesson workflow. Review-only requests should make no changes.

After saving, follow **Open lesson** to review and edit the draft. Click **Mark as ready** when satisfied.

Claude can attach approved images after the lesson content is saved, using direct public HTTPS image URLs or supported client file handoff. Unclass stores copies; attaching images replaces the section's entire image list. If your client generates images, review the actual result before approving its upload. When no usable URL or file handoff is available, add the image in the editor. Audio uploads and audio URL imports also use the editor.

## Permissions and safety

Read access covers your school's courses, lessons, pages, and sections, including teacher notes, authored exercise answers, and saved media references. It is not limited to the lesson you mention in chat.

Write access additionally permits creating and editing content, duplication, movement and reordering, marking lessons ready, archiving, and deletion. The skill keeps new lessons as drafts and requires an explicit request or confirmation for status changes and deletion. Courses are archived rather than deleted; removing a lesson used by a completed classroom archives it. Permanent deletion has no undo, and the latest successful save wins. Conversational approvals do not replace server-side authorization.

Even with read-only lesson access, the optional feedback tool can send a sanitized technical report to Unclass admins, attributed to the connected teacher, school, and client. Reports persist after disconnection. Do not include private lesson text, conversation transcripts, credentials, or personal details.

The integration does not expose student records, student submissions or progress, messages, personal dictionaries, classroom invitation links, or another school's content. Frozen classroom lesson copies cannot be edited. Personal information placed inside accessible lesson content or teacher notes can still be shared with Claude; avoid including it.

## What runs and where data goes

This package contains static JSON configuration, a Markdown skill, and an icon. It has no executable scripts, hooks, local MCP server, package downloads, additional telemetry, or local credential collection.

Claude connects over HTTPS to the [Unclass MCP server](https://school.unclass.app/mcp). Tool requests send the identifiers, queries, lesson text, exercises, approved image URLs or file references, and other authoring fields needed for the requested operation to Unclass. Unclass returns the requested course and lesson content, media references, and result links to Claude. Saved changes are stored in your Unclass school. The plugin does not independently upload your conversation or scan local files.

Authentication happens through Unclass OAuth, not by pasting a password or token into chat. The client handles access and refresh tokens; Unclass stores token secrets as hashes. Access tokens last 15 minutes, refresh tokens rotate, and the connection expires 30 days after authorization. If approved, identity permissions also share your account identifier and optionally email address.

Unclass stores its data in the EU; Anthropic processes content it receives under its own policies and your account settings, potentially outside the EU. See the [Unclass privacy policy](https://unclass.app/privacy) and [Anthropic privacy policy](https://www.anthropic.com/legal/privacy) for retention and processing details.

## Disconnect or get help

In the Unclass school portal, open **Account → AI assistant connections → Disconnect**. This revokes the connection without deleting lessons, undoing changes, or erasing content already received by Anthropic. Reauthorize after the 30-day expiry to continue. Removing the plugin is not a substitute for revoking the connection in Unclass.

- [Connection documentation](https://unclass.app/docs/claude)
- [Support](https://unclass.app/support)
- [Terms of service](https://unclass.app/terms)

## License

The plugin files are released under the [Unlicense](LICENSE). This does not license the Unclass application or service, users' lesson content, or grant trademark rights.
