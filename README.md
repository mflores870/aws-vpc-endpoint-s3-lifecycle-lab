# AWS VPC Endpoint & S3 Lifecycle Lab

A guided AWS Academy lab from my NETC-3302 cloud computing coursework at Northwest Vista College. The assignment introduced private S3 access through a VPC endpoint and S3 lifecycle management.

## Lab evidence

### S3 folder creation

![S3 console confirming folder creation](s3-folder-created.png)

### Object versions

![S3 console showing object versions with version IDs redacted](s3-object-versions.png)

The saved screenshots show folder creation and the object version view. They do not show the endpoint or lifecycle rule configuration, so those settings are not verified by the screenshots.

## Concepts from the assignment

- An S3 gateway endpoint can provide a private route from a VPC to S3.
- S3 versioning can retain multiple versions of an object.
- Lifecycle rules can transition eligible objects to another storage class or expire them according to a configured policy.

## Troubleshooting approach

If an instance cannot access S3 through a gateway endpoint, I would check the route table associated with its subnet, the endpoint policy, and the permissions on the bucket and IAM identity. I would also review any relevant network rules before retesting.

## What I learned

This lab helped me connect S3 object management with private cloud networking. Reviewing the versions view also reinforced the importance of checking what the console actually shows when verifying a change.

This was a guided educational lab. Account, bucket and version identifiers have been removed from the screenshots.
