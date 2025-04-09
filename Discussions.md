# 08.04.2025

## Present
Marko, David and Igor

## Notes

- Fix dataset/dataService to have correct behaviour: Json and pdf offers will be treated as separate datasets, one for each "representation"; the focus should be on type of distribution: HTTP-Pull or HTTP-push; check if initial data update is required
- Data Transfer flow:
   - Start transfer
   - Transferring bytes of data over supported dataPlane
   - Store on receiver side (if required by dataPlane); in case of HTTP, artifact needs to be uploaded into storage
   - Side which initiated sending bytes sends TransferCompleteMessage
   - Suspended transfer depends on selected dataPlane; http does not support "out of the box" suspend;
While S3 bucket-to-bucket supports

- Various transfer types:
    - Transfer one artifact/file 
    - Transfer one artifact/file "every day"
    - Streaming data transfer



- S3 Bucket to Bucket transfer
We should create webhooks or triggers, when artifact is downloaded, to address following:
   - webhooks/triggers MUST be created by connector using AWS SDK
   - on provider side, to trigger sending TransferComplete message
   - on consumer side, when artifact is "consumed" or viewed, increase policy usage
   - for http push transfer, webhook can fire request to connector so that connector checks once again if policy is valid; this use case covers that pre-signed URL is created one month ago, while agreement was ok, and consumer did not get data back then

- Investigate possibility to use Localstack

- Investigate MinIO regarding policies, rules and users

- Investigate direct [S3 to S3 bucket transfer](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/copy-data-from-an-s3-bucket-to-another-account-and-region-by-using-the-aws-cli.html) on different S3/AWS accounts

- Http-PUSH 
  When implemented, data address for receiving artifact will be handled by connector; this value should be predefined since connector must have this endpoint ready for accepting data; when artifact is received, it will be uploaded into storage and after that, consumer will send TransferCompleteMessage

- Change behavior to request data for Agreement that is still ok.
   - There is valid agreement
   - Consumer requests data over http plane
   - Sends TransferCompleteMessage; on both sides TransferProcess.COMPLETED
   - Consumer can request new TransferProcess for valid agreement -> on provider side this will fail since there is check to verify if TP for agreement exists.
   - One of possibilities is to create new TP(agreementId).INITIALIZED the moment when the previous TP changes to COMPLETED (in the same method use publisher to create TP initialized) but check

```
TransferProcess transferProcessInitialized = transferProcessRepository.findByAgreementId(transferRequestMessage.getAgreementId())
				.orElseThrow(() -> new TransferProcessNotFoundException("No agreement with id " + transferRequestMessage.getAgreementId() + 
					" exists or Contract Negotiation not finalized"));
```

will have to be updated, since it will return multiple results.
 
- S3 support
    - Phase 1: just replace storing artifacts/files into S3 instead Mongo
    - Phase 2: direct S3-S3 bucket transfer (might be split into several sub-phases)