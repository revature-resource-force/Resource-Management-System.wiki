## Email Service Setup

* The user first needs to create an AWS (Amazon Web Services) account and then set up an SES (Simple Email Service) account.

* You can only send emails to email addresses that are whitelisted in SES.
   * To whitelist an email  in SES, go to the SES Home screen, and then click on “Email Addresses” inside the Identity Management menu.
   * Then click on “Verify a New Email Address”, and input the email address you wish to whitelist in the text box.
   * Once said emailaddress has accepted the request, they will be whitelisted and be able to receive messages through the RMS Email Service. Both the sender and receiver must be whitelisted in order for email-service to work.

* To specify the email address that will be sending the message, set the SENDER string inside the EmailService.java class to the email address you want

* Set up a JSON template for the message which you want to send. This is just a JSON file (a text file) with the following format:
   * { "Template": {
   *   "TemplateName": "ConfirmRegistrationTemplate",
   *   "SubjectPart": "Revature Appointment Update",
   *   "HtmlPart": "<p>Your appointment with Revature has been updated. It is currently scheduled from <b>{{startTime}}</b> to <b>{{endTime}}</b> atbuilding <b>{{buildingName}}</b>.</p>",
   *   "TextPart": "Your appointment with Revature has been updated. It is currently scheduled from {{startTime}} to {{endTime}} at building {{buildingName}}."
   * }
   * }

* You need to create at least 5 of these templates, which should be called “ConfirmRegistrationTemplate”, “FormattedCancellationTemplate”, “ReminderTemplate”, “RevatureStyleConfirm”, and “UpdateTemplate”. To create each template, first download the AWS Command Line Interface (https://aws.amazon.com/cli/) and then run the following command in it, using the name of each template:
   * aws ses create-template --cli-input-json file://ConfirmRegistrationTemplate.json

* These templates will become visible in your SES account, under “Email Templates” inside the Email Sending menu. Note that these templates should also be specified inside the email-local.yml file, which is located in rms-config/src/main/resources/config/email-local.yml.

* To send a message, you can use Postman and specify the “localhost:4300/sendconfirmation” port, for example. You can also do it throughAngular. The message should be a JSON message with the following body format:
   * "email" : "email_address@gmail.com",
   * "startTime" : "2012-04-23T18:25:43.511Z",
   * "endTime" : "2020-04-23T18:25:43.511Z",
   * "buildingName" : "test",
   * "resourceName" : "test",
   * "reservationId" : "1"

* Make sure that the RMS Email Service is running before trying to send the message.