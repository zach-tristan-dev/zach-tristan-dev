# Izzudin Bin Mohamed Rashinudin · Zach Tristan

**Founder & Software Developer at Kyeree Industries · Singapore**

I build web interfaces and workflow tools for small teams. I focus on how people recover when a request arrives twice, a browser loses focus or a draft times out.

**[Explore my portfolio](https://zach-tristan-dev.github.io/project-portfolio/)** · [Project notes](https://github.com/zach-tristan-dev/project-portfolio#more-project-notes)

## Try the demos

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
      <p>Replay a quote, review an expiry date or recover a draft after a simulated timeout.</p>
      <a href="https://github.com/zach-tristan-dev/project-portfolio/blob/main/playground.html">Source</a> · <a href="https://github.com/zach-tristan-dev/project-portfolio/blob/main/check_playground.py">Tests</a> · <a href="https://github.com/zach-tristan-dev/project-portfolio/actions/workflows/checks.yml">Test runs</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://zach-tristan-dev.github.io/input-release-lab/">Input Release Lab</a></h3>
      <p>Hold the pad, drag away and release. Check the event log to see why it returned to idle.</p>
      <a href="https://github.com/zach-tristan-dev/input-release-lab/blob/main/input.js">Source</a> · <a href="https://github.com/zach-tristan-dev/input-release-lab/blob/main/test.py">Tests</a> · <a href="https://github.com/zach-tristan-dev/input-release-lab/actions/workflows/checks.yml">Test runs</a>
    </td>
  </tr>
</table>

## Behind the interface

**[Quote review in Python and SQLite](https://github.com/zach-tristan-dev/project-portfolio/blob/main/quote_queue.py)** handles a booking that arrives before the original quote. The [test suite](https://github.com/zach-tristan-dev/project-portfolio/blob/main/test_quote_queue.py) checks event ordering, duplicate deliveries, rollback and recovery after a restart.

**[Stillnote design notes](https://github.com/zach-tristan-dev/project-portfolio/blob/main/interfaces.md#stillnote--piano-service-concept)** explore how a piano owner can identify a faulty key by tapping it, even if they don’t know the note's name.

## How I work

I agree on acceptance checks up front, build with AI assistance and test how the interface behaves when someone interrupts a task. At handover I include source files, setup instructions and a walkthrough.
