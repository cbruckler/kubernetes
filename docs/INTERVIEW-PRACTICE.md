# Interview Practice - Fork Workflow Example

**Author**: cbruckler  
**Date**: April 23, 2026  
**Purpose**: Demonstrating fork workflow for Chainguard interview preparation

---

## What This Demonstrates

This file is a practice contribution to demonstrate understanding of:

1. **Fork Workflow**
   - Forked kubernetes/kubernetes to cbruckler/kubernetes
   - Cloned my fork locally
   - Added upstream remote

2. **Branch Management**
   - Created feature branch: `feature/interview-practice-contribution`
   - Working on isolated branch, not master

3. **Remotes Setup**
   ```
   origin   → cbruckler/kubernetes (my fork)
   upstream → kubernetes/kubernetes (original)
   ```

4. **Contribution Process**
   - Make changes on feature branch
   - Commit to feature branch
   - Push to my fork
   - Would create PR from my fork to upstream (not doing this for practice)

---

## Key Concepts

### Branches are Pointers
A branch is a pointer to a specific commit. When you create a branch, you're creating a new pointer, not copying files.

### Fork Ownership
- I don't have write access to kubernetes/kubernetes
- I DO have write access to cbruckler/kubernetes (my fork)
- My fork is an independent copy under my control

### Why Fork Workflow?
Used for:
- Open source contributions
- Projects where you're not a core maintainer
- External contributions to organizations

---

**This is practice only - not a real contribution to Kubernetes!**
