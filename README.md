# Get the Picture: privacy policy

Last updated 21 December 2026.

Get the Picture is a Jira app made by Peter Ma for Codegeist 2026. It runs on Atlassian Forge. We don't have a server of
our own, and we don't send what's on your tickets to anyone else.

## What the app keeps

- The request on a ticket that uses the app, and the parts it was split into.
- The replies people send about each part: their words, their pictures, and anything they circled.
- The Atlassian account ID of the person who sent each reply, said yes, or edited the request, with the time.
- If you make the sample tickets, which two tickets are yours.

We don't keep names or email addresses. The app asks Jira for people's names when it needs to show them.

A reply you haven't sent yet is only kept in your own browser.

## Where it's kept

All of it is in Atlassian's Forge storage, under your own Jira site's installation of the app. Only people who can see a
ticket in Jira can see what the app keeps about it.

The app's error logs are for fixing problems. They're held by Atlassian, and we don't write your replies or pictures to them
on purpose.

## The Rovo agent

If you ask the app's Rovo agent a question, the parts and replies on that ticket are given to Rovo so it can answer.
Atlassian runs Rovo under its own terms. The agent never gets the pictures themselves, only their descriptions.

## Deleting it

- Delete a ticket in Jira, and the app deletes what it kept about that ticket. If you delete a whole space or a parent
  ticket, Jira doesn't tell the app about the tickets inside it, so what it kept about those stays in your site's storage.
- "Remove the samples" deletes the two sample tickets and everything on them.
- Once a week the app asks Atlassian whether any of the accounts it has on record were closed. If one was, its account ID is
  removed. The words and pictures stay on the ticket, like a Jira comment would.
- If you uninstall the app, Atlassian handles deleting its stored data.

## Questions

Open an issue at https://github.com/chuckabox/get-the-picture-help/issues. Issues are public, so please don't put private
information from a ticket in one.
