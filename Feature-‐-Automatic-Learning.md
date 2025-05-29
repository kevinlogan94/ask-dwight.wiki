# Pre-Requisites
List of tasks that must be completed before we can start defining the automation pipeline.

- [Switch to Response API](https://github.com/kevinlogan94/ask-dwight/issues/11)
- [Add Thumbs Up/Down Feedback Feature](https://github.com/kevinlogan94/ask-dwight/issues/10)
- [Redesign Dwight Persona](https://github.com/kevinlogan94/ask-dwight/issues/25)


# Automated Fine-Tuning Pipeline

This pipeline outlines the steps your backend system would take to continuously fine-tune your AI model based on user feedback.

## 1. User Feedback Collection & Storage

When a user clicks the thumbs-up icon on the Dwight response, the app will send that feedback to our supabase database.

## 2. Automation Pipeline is Triggered

We will have daily trigger that fires every night at midnight to start the automated pipeline. This will be done through pg-cron on supabase to trigger our ai-fine-tuning-etl-process edge function.

## 3. Data Hygiene process

The edge function begins by pulling all the new feedback data and cleaning it. 
This includes...
- Removing duplicated entries
- Removing data that did not receive a thumbs up.
- Filter out examples that are too short (e.g., "hi", "hello")
- Filter out excessively long prompts and responses
- Remove responses that are off-topic, contain sensitive information, etc.
  - Keyword filtering to detect bad inputs.
  - This step is necessary because users could thumbs-up bad data, which would make the model worse.

## 4. Data Formatting Process

Take our clean data and format it into JSONL format. The format required for fine-tuning with openai.

## 4. Uploading Data to OpenAI

- Using the prepared JSONL file, your backend script (part of the scheduled job) calls the OpenAI API (client.files.create) to upload this data as a training file.
- It receives back a file_id from OpenAI, which identifies your uploaded training data.

## 5. Initiate Fine-tuning Job at OpenAI

Immediately after uploading the file, the edge function calls the OpenAI API (client.fine_tuning.jobs.create), providing:
- The file_id of your uploaded training data.
- The base model to fine-tune (e.g., gpt-4o-mini-2024-07-18, gpt-4.1-nano, gpt-3.5-turbo-0125).
- OpenAI initiates the fine-tuning process on their side and returns a job_id.

## 6. Trigger Fine-tuning Job Completion indicator

When fine-tuning is complete, we will have a webhook get triggered on OpenAIs end that will trigger our ai-fine-tuning-ready-process edge function.

## 7. Model Deployment & Configuration Update

The edge-function gets the fine-tuned model id from OpenAI (e.g., ft:gpt-4o-mini-2024-07-18:org_xyz::abcdef12).
We take the fine-tuned model ID and store it in our Supabase database and mark it as the active model. 

## 8. New fine-tuned model usage

The response API edge function will always pull the model that is marked as active. Now, all new calls will use the newly trained model. 

## 9. Performance Monitoring & Rollback

We can monitor the model's performance through the thumbs-up and thumbs-down responses. 

In the event of performance degradation or unexpected issues, we can update the active model to the latest stable model.

# Diagram
This diagram is a simplified version of the steps above.

![image](https://github.com/user-attachments/assets/4fe2602c-e912-4404-9581-3309c942432d)
