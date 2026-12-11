# Submission

Fork URL: https://github.com/AmiliusSylar/devops-lab-terraform-remote-state

## Files to commit

- [ ] `terraform/` with your `.tf` files (no state, no `.terraform/`)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the error of the second `terraform apply` while the first held the lock. What was written in S3 to cause it (`.tflock`), and what do you do if the process holding the lock crashed (`terraform force-unlock`) and what could go wrong?

**Your answer:**

The second apply failed because S3 returned 412 PreconditionFailed. The first Terraform process had already created a .tflock, so the second process couldn't get the lock.
The lock file stores details about who is using Terraform and what operation they're running. If the process crashes, I first check that it has really stopped, then use terraform force-unlock LOCK_ID to remove the stuck lock. The risk is unlocking while another process is still running. This could allow two processes to change the state at the same time and cause problems.
 
 Error: Error acquiring the state lock
│ 
│ Error message: operation error S3: PutObject, https response error StatusCode: 412, RequestID:
│ ZX88ZBPKP5JN6QW1, HostID:
│ aOdayjZC+A4791OpcKteOgaahm8rCmBQZYFIX5V6+yM097yFCxND3Nuk+NJI+cS8a9DqNP2lgOunrZ73uf2AndAjfs5u4Opo,
│ api error PreconditionFailed: At least one of the pre-conditions you specified did not hold
│ Lock Info:
│   ID:        dc51f35a-ceaa-97ca-7285-f6c4fe54b997
│   Path:      clippy-tfstate-amilius-686699774218/clippy/staging/terraform.tfstate
│   Operation: OperationTypeApply
│   Who:       amilius@DESKTOP-TLMSDE7
│   Version:   1.17.3
│   Created:   2026-12-11 14:23:25.861431648 +0000 UTC
│   Info:      
│ 
│ 
│ Terraform acquires a state lock to protect the state from being written
│ by multiple users at the same time. Please resolve the issue above and try
│ again. For most commands, you can disable locking with the "-lock=false"
│ flag, but this is not recommended.

### Q2. Paste `aws s3api list-object-versions` for your state key. Which version would you restore after a bad apply and how did you do it? What did `terraform plan` say afterwards?

**Your answer:**

I once again have cleared my history, so here's the one from the end of the lab. 

From my earlier output, I had:
- VJGbmmJkVlZy4KzK7aB9ee0JTjdEcW6S — the newer version, containing the bad apply.
- mUE5Nh0zWFTqdMaP7Tyij3Nurl2QMp5T — the older version, from before the bad apply. This is the one I restored. 

After I restored, Terraform Plan detected that the actual AWS parameter was still 3, while the main.tf was fixed 300 prior to. So it wanted to update the parameter from 3 to 300.

----------------------------------------------------------------------------------------------------------------------
|                                                 ListObjectVersions                                                  |
+------------------------------------------+------------------------------------+----------------------------+--------+
|  clippy/staging/terraform.tfstate        |  6N62Sz9Sxz8pamsW_xdlCK6rEtfIvcmx  |  2026-12-11T15:16:11+00:00 |  True  |
|  clippy/staging/terraform.tfstate        |  rF1CHX85qu0usryhrSP_LIQbzKn1ESPq  |  2026-12-11T15:00:45+00:00 |  False |
|  clippy/staging/terraform.tfstate        |  VJGbmmJkVlZy4KzK7aB9ee0JTjdEcW6S  |  2026-12-11T14:53:00+00:00 |  False |
|  clippy/staging/terraform.tfstate        |  mUE5Nh0zWFTqdMaP7Tyij3Nurl2QMp5T  |  2026-12-11T14:09:06+00:00 |  False |


### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

Your handle (from your IAM user name): amilius
== Your code ==
PASS  terraform fmt -check is clean
PASS  a backend "s3" block exists
PASS  the backend uses the bucket clippy-tfstate-amilius-686699774218
PASS  the backend uses native locking (use_lockfile = true), not DynamoDB
PASS  the backend has encrypt = true and a key
PASS  no state file, .terraform/ or tfvars committed
PASS  no AWS keys in the repository
== The state bucket ==
PASS  the bucket clippy-tfstate-amilius-686699774218 exists
PASS  versioning is Enabled
PASS  default encryption is on
PASS  all four public access block options are on
PASS  the state object clippy/staging/terraform.tfstate exists in the bucket
PASS  the state has at least 3 versions (initial migration, the bad apply, your rollback)
PASS  no stale lock is left (clippy/staging/terraform.tfstate.tflock)
== Terraform and the real world ==
PASS  no local state file: terraform/terraform.tfstate is absent or empty
PASS  the remote state tracks the three parameters
PASS  the three real parameters hold the values in the code (the bad apply is undone)
PASS  terraform plan finds nothing to change

ALL CHECKS PASSED (18/18)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Checking account 686699774218
Your handle: amilius
PASS  no parameters under /clippy/amilius/staging
PASS  the state bucket clippy-tfstate-amilius-686699774218 is gone
PASS  no .terraform/ directory or state file left in terraform/

TEARDOWN VERIFIED (3/3) in account 686699774218
