Wishalia is a self-hosted wishlist app for a family: several lists, recurring events (birthdays,
Christmas), gifts that several people chip in for, and a strict **anti-spoil** rule. The owner of a
list never sees who gave what, until they choose to lift the secret after the event.

> The name shown to people comes from `APP_NAME` (`Wishalia` by default). Logo, colours and fonts:
> [Branding](Branding).

| I want to                       | Read                                                               |
| ------------------------------- | ------------------------------------------------------------------ |
| Run it on my machine            | [Quick start](Quick-start)                                      |
| Find my way in the app          | [Management app](Management-app)                                |
| Install it on my phone          | [Install the app](Install-the-app)                                  |
| Bring my lists from elsewhere   | [Importing a list](Import)                                      |
| Give a list an icon or an image | [Pictures of the lists](List-pictures)                          |
| Group the volumes of a series   | [Series](Series)                                                |
| Move a wish to another list     | [Moving and copying](Move-and-copy)                                 |
| See what my family sees         | [Public view](Public-view)                                      |
| Deploy it on Kubernetes         | [Installation](Installation)                                    |
| Set a variable or a chart value | [Configuration](Configuration), [Chart values](Chart-values) |
| Understand the security model   | [Security](Security)                                            |
| Understand how it is built      | [Architecture](Architecture), [Data model](Data-model)       |
| Use the logo or the colours     | [Branding](Branding)                                            |
| Change or add a language        | [Languages](Languages)                                               |
| Contribute                      | [Development](Development)                                      |

The project is under way: the four components ship as images and a Helm chart, the APIs (management,
public view, REST v1) and the business rules (funding, anti-spoil) are in place, and the management
app has its first screens: signing in, the lists, the quick add, editing items, the events, sharing and the
settings, with passkeys, and imports lists from Wishlistr, a CSV or JSON file or pasted text. It installs on a phone, and the share menu adds a wish. The public view shows a shared list or event to the family, who reserve,
chip in and withdraw from it. Everything speaks French and English, in the reader's language.

---

_This page is generated from [docs/README.md](https://github.com/Arcanexus/wishalia/blob/main/docs/README.md): edit it there._
