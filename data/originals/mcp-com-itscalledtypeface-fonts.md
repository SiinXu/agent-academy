# it's called typeface MCP

A plugin from it's called typeface that helps Claude choose typefaces. Ask which
typeface to use for a landing page, a dashboard, a logo or a deck, and it recommends typefaces from a
tagged catalogue, pairs a heading face with a body face, tells you each one's
licence, and shows a preview before you commit.

It is a thin wrapper around one remote MCP server. Nothing runs on your machine.
The first time Claude uses it, you sign in with an it's called typeface account
(free to make). Each tool call uses one AI credit. A free account comes with
100 one-time AI credits, Patron has 750 AI credits a month, and Studio has
unlimited AI credits: https://itscalledtypeface.com/pricing

## What it adds

The server's tools let Claude:

- recommend typefaces for a mood, a use and a class, best fit first
- find a family by name, designer or foundry
- show one family in full: styles, axes, features, licence, CSS stack
- pair a heading face with a body face, with the reason
- set your own headline in up to four families, as a picture of each
- suggest what typeface is in a picture, from what Claude sees in it
- give the font files and CSS of a family under an open licence
- list the moods, uses, classes and scripts the catalogue knows
- show the typefaces you saved on the site, and your boards
- say which plan you are on, the AI credits used and left, and when they reset
  (this one uses no credit)

The skill, `/its-called-typeface:choose-a-typeface`, is for when you ask about
type: it picks typefaces from the catalogue and shows them in your own words.

Every tool is read-only. What you ask is never kept with your account: only how
many AI credits you have used.

## What it sends and fetches

The plugin is one skill and the address of one server. None of it runs on your
machine. It connects Claude to `https://itscalledtypeface.com/mcp`, and
everything it sends goes there: your sign-in, and what Claude passes to the
tools. Previews, family pages and font files are links on itscalledtypeface.com.
A family that isn't free links to its maker's own site. When you ask what
typeface is in a picture, the picture itself is never sent, only what Claude
reads from it.

Claude calls these tools only when you ask about type, or say yes when it
offers, and changes the type in your work only once you have chosen.

## Other apps

The same server works in ChatGPT, Cursor and other apps that take a remote MCP
server with a sign-in: https://itscalledtypeface.com/connect

## Try it

- "What font should I use for a fintech dashboard?"
- "Use a better font for this landing page. It should feel warm and editorial."
- "What pairs well with DM Sans for headings?"
- "Is Inter free for commercial use?"
- "Find me a free monospace font with italics for a code editor."
- "Show my headline 'Ship faster' in four typefaces."

## What it does not do

It hands over font files only for families under an open licence. For any
other family it says where the family comes from; get the files there, under
that licence.
