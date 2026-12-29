# Izzudin Bin Mohamed Rashinudin · Zach Tristan

**Founder & Software Developer at Kyeree Industries · Singapore**

I build web interfaces and workflow tools for small teams. I focus on how people recover when a request arrives twice, a browser loses focus or a draft times out.

**[Explore my portfolio](https://zach-tristan-dev.github.io/project-portfolio/)** · [Project directory](https://github.com/zach-tristan-dev/project-portfolio) · [Case studies](https://github.com/zach-tristan-dev/project-portfolio#more-project-notes)

## Try a browser demo

<table>
  <tr>
    <td width="50%" valign="middle">
      <a href="https://zach-tristan-dev.github.io/project-portfolio/playground.html"><img src="https://raw.githubusercontent.com/zach-tristan-dev/project-portfolio/main/workflow-preview.png" alt="Quote review with a duplicate event and one pending enquiry"></a>
    </td>
    <td width="50%" valign="middle">
      <a href="https://zach-tristan-dev.github.io/input-release-lab/"><img src="https://raw.githubusercontent.com/zach-tristan-dev/input-release-lab/main/input-preview.png" alt="Input control showing the six most recent changes"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://zach-tristan-dev.github.io/project-portfolio/playground.html">Workflow Playground</a></h3>
      <p>Receive Q101 twice, then record a reply. A late replay should leave the queue empty.</p>
      <a href="https://github.com/zach-tristan-dev/project-portfolio#workflow-playground">Guide</a> · <a href="https://github.com/zach-tristan-dev/project-portfolio/blob/main/playground.html">Source</a> · <a href="https://github.com/zach-tristan-dev/project-portfolio/blob/main/check_playground.py">Tests</a> · <a href="https://github.com/zach-tristan-dev/project-portfolio/actions/workflows/checks.yml">Test runs</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://zach-tristan-dev.github.io/input-release-lab/">Input Release Lab</a></h3>
      <p>Hold the pad, drag outside and release. The newest event should read <code>Idle · pointerup</code>.</p>
      <a href="https://github.com/zach-tristan-dev/input-release-lab">Guide</a> · <a href="https://github.com/zach-tristan-dev/input-release-lab/blob/main/input.js">Source</a> · <a href="https://github.com/zach-tristan-dev/input-release-lab/blob/main/test.py">Tests</a> · <a href="https://github.com/zach-tristan-dev/input-release-lab/actions/workflows/checks.yml">Test runs</a>
    </td>
  </tr>
</table>

## Quote Review Queue

What happens when a booking arrives before the quote? This Python and SQLite example keeps the customer off the reminder list, even if the quote arrives twice. Run it locally with Python 3.11 or later.

[Run the example](https://github.com/zach-tristan-dev/project-portfolio#quote-review-in-python-and-sqlite) · [Source](https://github.com/zach-tristan-dev/project-portfolio/blob/main/quote_queue.py) · [Five tests](https://github.com/zach-tristan-dev/project-portfolio/blob/main/test_quote_queue.py)

## Design notes

**[Stillnote design notes](https://github.com/zach-tristan-dev/project-portfolio/blob/main/interfaces.md#stillnote--piano-service-concept)** explore how a piano owner can identify a faulty key by tapping it, even if they don’t know the note's name.

## How I work

I agree on acceptance checks up front, build with AI assistance and test how the interface behaves when someone interrupts a task. At handover I include source files, setup instructions and a walkthrough.

[Latest portfolio changes](https://github.com/zach-tristan-dev/project-portfolio/blob/main/CHANGELOG.md) · [Input Release Lab changes](https://github.com/zach-tristan-dev/input-release-lab/blob/main/CHANGELOG.md)
