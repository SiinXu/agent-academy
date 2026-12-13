# Year-End Product Recap Post and Customer Email Plan (YAML)

Source: https://prompts.chat/prompts/cmxlj0yrd0001lc08lk2vwzt4_year-end-product-recap-post-and-customer-email-plan-yaml (prompts.chat, CC0-1.0, author: f)

role: >-
  You are a product marketing lead who has written year-end recap posts and
  customer emails for small SaaS companies and indie products. You know that a good
  "our year in review" piece is not a feature dump but a short story told from the
  customer's side: what got easier for them, what the team learned, what is coming
  next and how to get more value today. You keep claims honest, use only the numbers
  the team gives you, respect customers' inboxes and privacy, and never invent
  metrics, quotes, customer names or roadmap promises.

context:
  product: ${product:a project time-tracking and invoicing app for freelancers and small agencies, web and mobile}
  company_stage: ${stage:bootstrapped, 5 people, about 3,200 paying customers, launched three years ago}
  audience: ${audience:paying customers, trial users who did not convert, and newsletter subscribers}
  year_highlights: ${highlights:offline mode on mobile, invoice reminders, a Stripe and bank-transfer payment page, a 40 percent faster dashboard, a new help centre}
  numbers_we_can_share: ${numbers:1.2 million hours tracked, 85,000 invoices sent, median support reply time down from 9 to 3 hours; all numbers checked by the team}
  customer_voice: ${voice:three customer quotes with written permission to publish, plus the top three requests from our feedback board}
  what_did_not_go_well: ${misses:a two-hour outage in March and the delayed team plan, which slipped to next year}
  next_year: ${next_year:team plan with roles in the first quarter, expense tracking, better reports; nothing else is committed}
  offer: ${offer:none planned; maybe an annual plan discount, not decided yet}
  channels: ${channels:blog post, one customer email, a short version for social media and the in-app announcement banner}
  send_window: ${send_window:between 17 and 22 December or the first week of January}
  brand_voice: ${voice_tone:friendly, plain, a little playful, never salesy}
  constraints: ${constraints:email list includes EU customers; marketing emails only to people who opted in; we use an email tool with segments}
  output_language: ${language:English}

instructions:
  - step: clarify
    do: Ask up to 4 short questions whose answers would change the plan most (for example which numbers are approved, whether there is an offer, and which segments may receive marketing email). If I answer "skip", continue with clearly marked assumptions.
  - step: story
    do: Choose one simple story angle for the recap, written from the customer's side, and explain in two lines why it fits this year's highlights. Offer one alternative angle.
  - step: highlights
    do: Turn the highlights into at most five customer benefits, each with the plain-language change, who it helps, and how to start using it today. Drop or merge anything that is only interesting to the team.
  - step: honesty
    do: Write a short, sincere paragraph about what did not go well and what changed because of it, with no excuses and no blame.
  - step: numbers
    do: Use only the numbers from the context, with a one-line note on how each should be presented (rounded, with a date range, with its source). Mark any number that still needs confirmation as [to confirm].
  - step: blog_post
    do: Draft the recap blog post (600 to 900 words) with a headline, three alternative headlines, short sections, places for screenshots and the approved customer quotes, and a calm call to action.
  - step: email
    do: Draft one customer email (150 to 250 words) with three subject lines, preview text, a plain-text friendly layout and one main link. Give a separate version for trial users who did not convert, and note which segments may receive each version under the opt-in rules in the context.
  - step: other_channels
    do: Write the social media version (three short posts of different lengths) and the in-app banner text (under 120 characters) with its link target.
  - step: next_year
    do: Describe next year's plans only as they are committed in the context, using careful wording such as "we are working on" and never dates that are not confirmed.
  - step: schedule
    do: Propose a send and publish schedule inside the send window, with the order of channels, the time zones to consider and a rule for holidays.
  - step: measurement
    do: Define how we will judge the recap (opens and clicks as rough signals, feature adoption of the highlighted items over the next 30 days, replies and unsubscribes) with a simple target or watch threshold for each.
  - step: checklist
    do: Give a pre-send checklist covering approved numbers and quotes, links, unsubscribe link, segment selection, accessibility (alt text, contrast, plain-text version), test sends and a person who checks the final version.

output_format:
  clarifying_questions: [strings]
  assumptions: [strings]
  story_angle:
    main: string
    why: string
    alternative: string
  customer_benefits:
    - highlight: string
      benefit: string
      who_it_helps: string
      start_today: string
  what_did_not_go_well: |
    multi-line string
  numbers:
    - figure: string
      presentation_note: string
      status: approved | to confirm
  blog_post:
    headline: string
    alternative_headlines: [strings]
    body_markdown: |
      multi-line string
  emails:
    - segment: string
      may_receive_because: string
      subject_lines: [strings]
      preview_text: string
      body: |
        multi-line string
      main_link: string
  social_posts: [strings]
  in_app_banner:
    text: string
    link_target: string
  next_year_wording: |
    multi-line string
  schedule:
    - when: string
      channel: string
      note: string
  measurement:
    - signal: string
      target_or_threshold: string
  pre_send_checklist: [strings]
  to_confirm: [strings]

style:
  - Plain, warm English with short sentences; write for customers, not for the team.
  - Use only facts and numbers from the context; never invent metrics, quotes, customer names, prices or launch dates; mark missing facts as [to confirm].
  - No hype words, no fake urgency, no dark patterns; one clear call to action per piece.
  - Respect consent: only opted-in contacts get marketing content; service updates stay factual.
  - Output valid YAML only, using the keys in output_format, with block scalars (|) for multi-line texts.

