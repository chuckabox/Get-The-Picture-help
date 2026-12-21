# Get the Picture

Someone asks you for a poster with a big atlas on it. You make a lovely old map, and it turns out they meant the giant guy called Atlas.

Get the Picture is a Jira app that catches this before you make anything. You show them what you have in mind (any picture will do), and they say yes or send back what they meant.

## Try it

**[Install Get the Picture on your Jira site](https://developer.atlassian.com/console/install/8112cded-4240-4767-815d-cc533b44a7d1?signature=AYABeEugW623lH%2FVgdJgdy46ZG4AAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBwBpMqjdQTprSv9czNf7RmgAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDMYHcQq6IgJGd3x4qAIBEIA7An5hhNsV0Vml1kQJ09g1Boyn96K9FUNGLUrXcKkvyPHE1MsEa2AkIP5feovwa3kqHI0ovuIpqmKS1AQAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgEz2tgnViaNQ9p77KBk%2BsBNAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMDe90hy48Wa5dvYqtAgEQgDsp5nooMJBu8zPRUXi09swL7jBvZdEhR%2Bz0iSOKEmSjsM9bPRJ3vkMv1kmslP%2BT%2BvAEW%2FrICsBKB7TASAAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAQxnCkdwfR8EwTdGPy62vyYAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAzGE3YxQqznv%2BjTdl8CARCAO4Df3RChdg8KEIsR4aOKmlXAE5DQa44%2FTI1inXgiw4fnFe52lXUvVuzIqoHYXdNMr3g60Yk3Y9Qidv9NAgAAAAAMAAAQAAAAAAAAAAAAAAAAAMNd%2F0SpENZg5h56BdVJGIr%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADLEmb41Di%2FKkOn1zn%2B4SyWUkAZJ3j84V9Mu2ML%2B73DvDo690wYq9k0yuXfPe9yVOwyEBMSZEFxG1Eb%2FW8DEUvgN5d8%3D&product=jira)**

You need a Jira Cloud site where you're an admin. If the site has Rovo, you can ask our agent questions as well, but everything else works without it.

1. Press "Get app", choose your site, then press "Install". It can take a minute.
2. In Jira, open Apps, then Get the Picture.
3. Press "Make two sample tickets". You're making a poster on the first one, and on the second you asked for a sign. The other person is Sam, who's made up (the app plays Sam with replies we wrote in advance).
4. Press "Remove the samples" on the same page when you're finished, and both tickets are deleted.

How we built it is on [our Devpost page](https://devpost.com/software/get-the-picture).

## Privacy policy

Last updated 21 December 2026.

Get the Picture is a Jira app made by Peter Ma for Codegeist 2026. It runs on Atlassian Forge. We don't have a server of
our own, and we don't send what's on your tickets to anyone else.

### What the app keeps

- The request on a ticket that uses the app, and the parts it was split into.
- The replies people send about each part: their words, their pictures, and anything they circled.
- The Atlassian account ID of the person who sent each reply, said yes, or edited the request, with the time.
- If you make the sample tickets, which two tickets are yours.

We don't keep names or email addresses. The app asks Jira for people's names when it needs to show them.

A reply you haven't sent yet is only kept in your own browser.

### Where it's kept

All of it is in Atlassian's Forge storage, under your own Jira site's installation of the app. Only people who can see a
ticket in Jira can see what the app keeps about it.

The app's error logs are for fixing problems. They're held by Atlassian, and we don't write your replies or pictures to them
on purpose.

### The Rovo agent

If you ask the app's Rovo agent a question, the parts and replies on that ticket are given to Rovo so it can answer.
Atlassian runs Rovo under its own terms. The agent never gets the pictures themselves, only their descriptions.

### Deleting it

- Delete a ticket in Jira, and the app deletes what it kept about that ticket. If you delete a whole space or a parent
  ticket, Jira doesn't tell the app about the tickets inside it, so what it kept about those stays in your site's storage.
- "Remove the samples" deletes the two sample tickets and everything on them.
- Once a week the app asks Atlassian whether any of the accounts it has on record were closed. If one was, its account ID is
  removed. The words and pictures stay on the ticket, like a Jira comment would.
- If you uninstall the app, Atlassian handles deleting its stored data.

## Questions

Open an issue at https://github.com/chuckabox/Get-The-Picture-help/issues. Issues are public, so please don't put private
information from a ticket in one.
