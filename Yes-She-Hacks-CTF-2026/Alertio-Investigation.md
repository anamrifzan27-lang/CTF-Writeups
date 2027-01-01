# Alertio — Webhook Configuration Investigation

## Challenge Information

- **CTF:** Yes She Hacks CTF 2026
- **Platform:** WebVerse Labs
- **Category:** Web Exploitation
- **Difficulty:** Not confirmed
- **Points:** 250
- **Status:** Unsolved
- **Focus:** YAML configuration, webhook actions, application behaviour

## Overview

Alertio was a web-based monitoring and alerting application. The challenge involved investigating its alert rules, configuration handling, and webhook execution behaviour.

The objective was to understand how alert rules were imported and processed, and whether the application's configuration handling could be abused.

## Investigation

### 1. Exploring the YAML Import Functionality

I started by examining the application's YAML rule import functionality.

I tested how the application handled YAML configurations and observed that duplicate keys were accepted, with the last occurrence taking precedence.

I also experimented with additional fields, including severity, to understand how the application processed imported configurations.

### 2. Testing Template Injection

I tested whether the application evaluated template expressions by submitting:

`{{7*7}}`

The expression was displayed literally rather than being evaluated.

Based on this test, I did not establish a Server-Side Template Injection (SSTI) vulnerability.

### 3. Investigating Webhook Configuration

I explored the webhook action and submitted a test configuration:

```yaml
name: Webhook config test
message: Testing webhook configuration
action: webhook
url: https://example.com
```

The application accepted and stored the configuration.

This demonstrated that webhook configurations could be submitted, but did not confirm that the webhook was successfully executed.

### 4. Examining Alert Rule Execution

I attached a test policy to the **Elevated error rate** monitor.

I also investigated the application's worker behaviour and learned that rules were stored as individual files and processed by a worker.

The application documentation indicated support for several actions:

- Log
- Slack
- Email
- Webhook

However, the monitor continued displaying its original log notification message:

`[log] alert notification dispatched`

I could not establish that the webhook action had actually executed.

## Observations

During the investigation, I established the following:

- YAML imports accepted duplicate keys, with the last value taking precedence.
- Additional configuration fields could be accepted.
- Template expressions were rendered literally in my test.
- Webhook configurations could be submitted and stored.
- The worker was responsible for processing stored rules.
- Successful webhook execution was not verified.

## Security Concepts Explored

- YAML configuration handling
- Webhook integrations
- Alert rule processing
- Background worker execution
- Potential server-side template injection
- Application behaviour and validation

## Conclusion

I was unable to solve Alertio before the CTF time limit expired.

Although I did not obtain the challenge flag or confirm a successful exploit, the investigation provided practical experience examining configuration handling, understanding background processing, and testing application behaviour.

This challenge highlighted the importance of distinguishing between an accepted configuration and a successfully executed action.

**Result:** Unsolved — investigation documented for future learning.
