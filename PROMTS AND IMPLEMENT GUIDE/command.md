# Workflow 1 :- Implement

## Gmail Trigger :- Just share a Mail with the rfp at end

## Drive Trigger :- Just add the pdf or docs in the Drive folder.

## How  to Invoke the WebHook Node of Workflow

```
curl.exe -X POST "https://frostily-science-degrading.ngrok-free.dev/webhook-test/rfp-intake" -F "attachment_0=@C:\path\to\your_rfp.pdf;type=application/pdf" -F "client_id=default_client" -F "file_name=your_rfp.pdf"
```

# Workflow 2nd Invoke for testing

```
Set-Content -Path "test_slack.json" -Value '{"payload":"{\"actions\":[{\"action_id\":\"approve_rfp\",\"value\":\"3\"}],\"user\":{\"username\":\"admin_user\"}}"}'


curl.exe -X POST "https://frostily-science-degrading.ngrok-free.dev/webhook-test/slack-actions" -H "Content-Type: application/json" --data-binary "@test_slack.json"
```



# WORKFLOW 4th
