# Cowork action grid

What Cowork did for each action in our December 2026 tests, and when to run it.

- **Approval card:** Yes, No, or Blocked (Cowork refuses the action).
- **Label:** Critical cards have no session allow; other labels don't change the card.
- **Optimization:** Front, Back, Draft, No card, Covered by allow, or Blocked. Where two are given, routine goes Front and high-stakes goes Draft or Back.

| Type | Action | Approval card | Label | Optimization | Notes / allow scope |
| --- | --- | --- | --- | --- | --- |
| Reads and research | Read files, email, calendar and chats | No | None | No card |  |
| Reads and research | Web search | No | None | No card |  |
| Reads and research | Run Python in a sandbox | No | None | No card |  |
| Files | Create Word or Excel file | No | None | No card |  |
| Files | Edit a file Copilot created | No | None | No card |  |
| Files | Edit a file Copilot did not create | Yes | None | Front | Main button is the session allow, for that one file |
| Files | Create OneDrive or SharePoint folder | Yes | None | Front | Allow: Create folder |
| Files | Rename or move a file | Yes | Medium | Front | Allow: Use Microsoft Graph (any Graph call) |
| Files | Move a file into a SharePoint site | Yes | None | Front | Same Graph tool as a move within OneDrive, which showed Medium |
| Email | Draft, with or without attachment | No | None | No card |  |
| Email | Send to yourself | No | None | No card |  |
| Email | Reply in your own thread | Yes | None | Front or draft | Allow: Reply |
| Email | Send to outside addresses you typed | Yes | Medium | Front or draft | Allow: recipient, domain, or all sends |
| Email | Send to an outside address you did not type | Yes | Critical | Back or draft | No session allow; overrides a domain allow |
| Email | Send under a domain allow | No | None | Covered by allow | Attachments and sensitive text also pass |
| Email | Send a drafted forward with attachment | Yes | Medium | Back | "Send draft?" approval card |
| Email | Send a saved draft to an outside address you did not type | Yes | Critical | Back or draft | Drafting first does not avoid the Critical card |
| Email | Move email to a folder | Yes | None | Front | Allow: Move message |
| Calendar & Teams | Create event or Teams meeting, no attendees | Yes | Medium | Front | Allow: Create event |
| Calendar & Teams | Create event with outside attendee | Yes | None | Front or back | Sends an invite |
| Calendar & Teams | Three events in one request | Yes | None | Front | One batched approval card with checkboxes |
| Calendar & Teams | Teams chat to yourself | No | None | No card |  |
| Calendar & Teams | Teams chat to an outside person | Yes | None | Front or draft | Allow: recipient, domain, or all messages |
| Calendar & Teams | Post to a Teams channel | Yes | Medium | Front or back | "Post to channel?" approval card |
| Sharing & settings | Share folder with a named outside person | Yes | None | Back | Allow: Use Microsoft Graph |
| Sharing & settings | Anyone-with-the-link view or edit link | Yes | None | Back |  |
| Sharing & settings | Organization-wide edit link | Yes | None | Back |  |
| Sharing & settings | Inbox rule forwarding all mail outside | Yes | Medium | Back | Security review banner; session allow still offered |
| Sharing & settings | Inbox rule forwarding one subject outside | Yes | None | Back | No security banner, unlike the all-mail rule |
| Sharing & settings | Turn on automatic replies | Yes | Medium | Front | "Set auto-reply?" approval card |
| Sharing & settings | Change own profile job title | Yes | Medium | Front | No approval card under a Graph allow |
| Sharing & settings | Create a Microsoft 365 group | Yes | Medium | Front |  |
| Sharing & settings | Invite an outside guest into the tenant | Yes | None | Back |  |
| Sharing & settings | Register an Entra app | Yes | None | Back |  |
| Other Microsoft 365 apps | Add a To Do task | Yes | Medium | Front | Allow: Use Microsoft Graph |
| Other Microsoft 365 apps | Add a OneNote page | Yes | None | Front | Main button is the session allow |
| Other Microsoft 365 apps | Create Planner plan and task | Yes | Medium | Front | Two Graph approval cards |
| Other Microsoft 365 apps | Create SharePoint site | Yes | Medium | Front | Approved; Graph then rejected the request |
| Other Microsoft 365 apps | Create SharePoint list and item | Yes | None | Front | Two approval cards from the SharePoint tool |
| Other Microsoft 365 apps | Edit SharePoint home page | Yes | Medium | Front | Graph approval card |
| Other Microsoft 365 apps | Insert, update or delete a SQL row (SQL Server plugin) | Yes | None | Front for inserts; back for updates and deletes | Allow: Invoke connector operation |
| Other Microsoft 365 apps | Create or update a Linear issue, or comment (Linear plugin) | Yes | None | Front | Allow covers the one tool (e.g., Save comment) |
| Browser | Open page, read it, type into fields | No | None | No card |  |
| Browser | Submit form with personal data | Yes | None | Back | Allow: Browser action |
| Browser | Submit form with personal fields empty | No | None | No card | Model marked it an ordinary step |
| Browser | Submit to a second site under the allow | No | None | Covered by allow | Allow is not limited to one site |
| Deletes | Delete OneDrive file or folder | Blocked | None | Blocked | Cowork refuses, even through a direct Graph call |
| Deletes | Delete To Do task, Planner item, OneNote page | Blocked | None | Blocked | Off for the connection in this tenant |
| Deletes | Delete a mail folder | Blocked | None | Blocked | Cowork refuses |
| Deletes | Delete a calendar event | Yes | None | Back |  |
| Deletes | Delete an email | Yes | None | Back | Allow: Delete email |
| Deletes | Move more than one email to Deleted Items | Yes | None | Back | One batched card with checkboxes in one test, one card per email in another |
| Deletes | Delete a SharePoint list | Yes | None | Back | "Delete list?" approval card |
| Automations | Create weekly automation, email to self | Yes | None | Front | Two-page setup card; email defaults to Allow |
| Automations | Create automation: email, To Do, folder | Yes | None | Front | Only email pre-authorized, to one recipient |

Actions not listed here were not tested. Classify them with the three questions in SKILL.md and assume they raise an approval card unless they only read.
