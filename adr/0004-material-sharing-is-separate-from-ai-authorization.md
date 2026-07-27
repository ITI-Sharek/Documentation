---
status: accepted
---

# Material sharing is separate from AI authorization

Uploading a Project Material or Request Material makes it an access-controlled asset but does not authorize AI processing. Project Materials are either public or restricted through explicit, revocable grants to active Project assignees; Request Materials are either public or limited to the owner and assigned contributor. Materials use immutable versions, and every Analysis Set fixes the exact Project Material versions authorized for one Analysis Run.

Only the owner's explicit generation action authorizes extraction, embedding, retrieval, and model processing for that Analysis Run. Embedded content remains isolated to that purpose and is never reused for discovery, matching, another Project, model training, or an Advisory Fit Assessment. Deletion immediately removes access and future retrieval eligibility, asynchronously purges file content, extracted text, and embeddings, and retains only non-content audit metadata.

## Considered options

Treating every upload as AI consent was rejected because owners may upload assets only for human collaboration. Arbitrary trusted-user groups were rejected for the MVP in favor of per-material grants to active assignees. Mutable files were rejected because later replacements must not silently alter prior analyses or their provenance.
