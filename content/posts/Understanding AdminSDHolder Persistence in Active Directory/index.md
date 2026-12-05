---
title: "Understanding AdminSDHolder Persistence in Active Directory"
date: 2025-12-17
draft: false
tags: ["AdminSDHolder", "Active Directory", "Red Team Dairy", "Privilege Escalation", "Red Teaming"]
showToc: true
description: "A detailed look into Active Directory AdminSDHolder, SDProp, protected groups, ACL manipulation, and persistence."
---

---

## Introduction

What's up folks!

In Active Directory, not every user and group is treated equally. Some accounts have access to critical domain resources, and compromising them can potentially give an attacker control over the entire domain.

Think about groups like:

* Domain Admins
* Enterprise Admins
* Schema Admins
* Administrators
* Account Operators
* Backup Operators
* Server Operators

These are some of the high-privileged groups that Active Directory considers protected.

Now, imagine an administrator accidentally changes the permissions of one of these groups. Or, even worse, an attacker with sufficient privileges modifies its ACL to maintain access.

How does Active Directory protect these objects from unauthorized permission changes?

Well, that's where **AdminSDHolder** and **SDProp** come into the picture.

At first glance, these mechanisms look like just another security feature in Active Directory. But when understood from a Red Team perspective, they reveal an interesting persistence opportunity.

Let's break it down!

---

## What are we looking at?

Let's assume we already have **Domain Admin** privileges in an Active Directory environment.

At this point, we have significant control over the domain. We can manage users, groups, computers, permissions, and several other domain resources.

Now, let's consider a simple scenario.

We create a new domain user called `xyz` and add it to the `Domain Admins` group.

We also modify permissions on a protected object and grant `xyz` additional rights.

Sounds simple, right?

But there's a problem.

Active Directory has a protection mechanism that periodically checks the permissions of privileged objects and restores their security descriptors to a predefined configuration.

So even if someone modifies the ACL of a protected account or group, those changes may not survive.

This mechanism is called **SDProp (Security Descriptor Propagator)**.

And the object responsible for holding the reference security permissions is **AdminSDHolder**.

Before going further, let's understand both of them.

---

## What is AdminSDHolder?

`AdminSDHolder` is a special container object created inside every Active Directory domain.

Its location is:

```text
CN=AdminSDHolder,CN=System,DC=corp,DC=local
```

The important thing to understand is that AdminSDHolder contains a security descriptor that acts as a template for protected Active Directory accounts and groups.

In simple words, it stores the permissions that Active Directory expects certain high-privileged objects to have.

Whenever SDProp runs, it compares the security descriptors of protected objects against the security descriptor configured on AdminSDHolder and applies the AdminSDHolder permissions.

So, even if someone modifies the ACL of a protected group or account, SDProp can overwrite those changes during its next propagation cycle.

**Think of AdminSDHolder as the permission template and SDProp as the mechanism that applies that template.**

### Where can we find AdminSDHolder?

Open `Active Directory Users and Computers`.

Make sure `Advanced Features` is enabled.

Navigate to:

```text
Domain → System → AdminSDHolder
```

Alternatively, you can inspect the object using Active Directory administrative tools.

The important thing here is its `Security` tab, where we can examine the permissions configured on the object.

![AdminSDHolder Object](adminsdholder.png)

---

## What is SDProp?

Now that we understand AdminSDHolder, let's look at the mechanism that makes it important.

**SDProp (Security Descriptor Propagator)** is an Active Directory process responsible for applying the security descriptor from AdminSDHolder to protected accounts and groups.

By default, SDProp runs approximately every 60 minutes on the Domain Controller holding the **PDC Emulator FSMO role**.

During this process, Active Directory identifies protected objects and applies the security descriptor stored on AdminSDHolder.

This helps ensure that unauthorized or accidental permission changes on protected objects do not remain in place.

### How does SDProp work?

Let's simplify the process:

1. Active Directory has a special object called `AdminSDHolder`.
2. AdminSDHolder contains a predefined security descriptor.
3. SDProp periodically identifies protected accounts and groups.
4. It applies the AdminSDHolder security descriptor to those protected objects.
5. Any conflicting ACL modifications on those objects can be overwritten.

<pre>
AdminSDHolder
      |
      | Security Descriptor
      |
      v
     SDProp
      |
      | Periodic propagation
      |
      v
Protected Groups and Accounts
      |
      v
Updated Security Descriptors
</pre>

The default interval is approximately 60 minutes, but the process can also be triggered manually by an administrator.

**Important:** SDProp does not simply reset every account in the domain. It operates on objects identified as protected by Active Directory's protected-group mechanism.

---

## What are Protected Groups and Accounts?

Now comes an important part.

Active Directory does not apply AdminSDHolder protection to every user and group.

Instead, it maintains a list of protected groups and accounts that have elevated privileges.

Some examples include:

| Protected Group | Purpose |
|---|---|
| Domain Admins | Administrative control over the domain |
| Enterprise Admins | Administrative privileges across the forest |
| Schema Admins | Permission to modify the AD schema |
| Administrators | Built-in administrative group |
| Account Operators | Delegated account management privileges |
| Backup Operators | Backup and restore privileges |
| Server Operators | Certain server administration privileges |

There are other protected groups as well, and the exact scope depends on the Active Directory configuration.

When an account belongs to one of these protected groups, it can become subject to AdminSDHolder protection.

### What is `adminCount`?

You may have noticed an attribute called `adminCount` when enumerating Active Directory users.

This attribute is particularly interesting when investigating protected accounts.

For accounts that have been identified as protected, Active Directory commonly sets:

```text
adminCount = 1
```

This attribute is an indicator that the account has been protected by the AdminSDHolder mechanism.

However, there is something important to remember.

`adminCount = 1` does not necessarily mean that the account is currently a member of a protected group.

If an account is removed from a protected group, its `adminCount` attribute may remain set to `1`. Its permissions and inheritance settings may also require administrative cleanup.

So don't blindly assume that every account with `adminCount = 1` is currently privileged.

---

## Understanding ACL Inheritance

Before moving into the persistence scenario, we need to understand one more concept: **ACL Inheritance**.

In Active Directory, permissions can be inherited from parent objects.

For example, an object inside an Organizational Unit (OU) can inherit permissions configured on that OU.

This makes permission management much easier because administrators don't have to manually configure permissions on every individual object.

However, protected accounts have an additional security mechanism.

When an object is protected by AdminSDHolder, its normal ACL inheritance is disabled.

This prevents permissions configured on parent containers from automatically affecting the protected object.

That's one of the reasons why simply changing permissions on a parent OU may not work as expected for privileged accounts.

You can inspect the inheritance status through:

```text
Active Directory Users and Computers
→ Select User
→ Properties
→ Security
→ Advanced
```

For protected objects, you will commonly notice that inheritance is disabled.

---

## AdminSDHolder Persistence - The Interesting Part

Now let's connect everything we have learned.

Assume an attacker has already compromised an account with sufficient privileges to modify the AdminSDHolder security descriptor.

The attacker wants to maintain access to privileged Active Directory objects.

A normal ACL modification on a protected group or account might be overwritten by SDProp during its next propagation cycle.

So modifying the protected object directly is not necessarily a reliable way to maintain that permission.

But what if the attacker modifies the permission template itself?

That's where AdminSDHolder abuse comes into the picture.

### Understanding the attack concept

Consider the following scenario:

1. An attacker compromises a sufficiently privileged domain account.
2. The attacker obtains the ability to modify the security descriptor of AdminSDHolder.
3. An unauthorized principal is added to the AdminSDHolder ACL with dangerous permissions.
4. During the next SDProp cycle, the modified security descriptor is propagated to protected accounts and groups.
5. The unauthorized permissions can consequently appear on multiple protected objects.

In other words, instead of modifying individual protected groups, the attacker tampers with the template that SDProp uses to enforce their permissions.

<pre>
       Attacker
          |
          v
  AdminSDHolder ACL
          |
          | Unauthorized permission change
          |
          v
        SDProp
          |
          | Security Descriptor Propagation
          |
          v
  Protected Groups and Accounts
          |
          v
 Unauthorized Permissions
</pre>

This is why AdminSDHolder abuse is considered a persistence technique.

Even if defenders manually correct permissions on individual protected accounts, the compromised AdminSDHolder template may cause those permissions to reappear during a subsequent propagation cycle.

**The key takeaway: SDProp can become the mechanism that repeatedly distributes the attacker's unauthorized permissions.**

---

## Why This Matters (From an Attacker's Perspective)

From a Red Team perspective, AdminSDHolder abuse is particularly interesting because it targets a central permission template rather than relying on modifications to a single privileged account.

Consider what happens if an attacker successfully modifies AdminSDHolder:

* The unauthorized permission can propagate to multiple protected objects.
* Correcting only one affected account may not solve the underlying issue.
* The modified permissions can survive normal SDProp propagation cycles.
* The attacker may retain an additional route to privileged accounts and groups.

However, we should not automatically classify this technique as low-noise.

Modifying AdminSDHolder is a significant security-sensitive change and can be detected through directory auditing, ACL monitoring, and comparison against a known-good security baseline.

The real impact depends on the permission granted, the affected objects, and the privileges of the principal receiving those permissions.

---

## Detection and Investigation

Now let's look at the defensive side.

If AdminSDHolder abuse is possible, defenders should monitor the object itself and the protected accounts receiving its permissions.

### 1. Monitor AdminSDHolder ACL Changes

The first thing to investigate is whether the security descriptor of AdminSDHolder has been modified unexpectedly.

Pay attention to:

* Unexpected principals in the ACL.
* New entries granting powerful permissions.
* Unexpected ownership changes.
* Changes to existing administrative permissions.

The presence of an unfamiliar principal with powerful permissions should be investigated immediately.

### 2. Monitor Active Directory Security Events

Windows Security auditing can help identify suspicious directory permission changes.

Some useful event IDs include:

| Event ID | Description |
|---|---|
| 4662 | An operation was performed on an Active Directory object |
| 5136 | A directory service object was modified |
| 5137 | A directory service object was created |
| 5139 | A directory service object was moved |
| 5141 | A directory service object was deleted |

For AdminSDHolder investigations, Event ID `5136` is particularly useful when Directory Service Changes auditing and the appropriate SACLs are configured.

Event ID `4662` can also provide useful information about operations performed on directory objects when the required auditing is configured.

Remember that enabling the audit policy alone is not always enough. Appropriate auditing configuration and SACLs are also required to generate the events you expect.

### 3. Check Protected Accounts

Investigate accounts that have unexpected privileged group memberships or suspicious permission changes.

The `adminCount` attribute can help identify accounts that have previously been marked as protected, but it should not be treated as definitive proof of current privilege.

### 4. Compare ACLs Against a Known-Good Baseline

A good defensive approach is to maintain a baseline of the AdminSDHolder security descriptor.

Periodically compare the current ACL against that baseline.

Any unexpected changes should be investigated, especially when they involve unknown principals or excessive permissions.

---

## Mitigation and Hardening

So, how do we protect our Active Directory environment?

Here are some important recommendations:

* Restrict permissions to modify the AdminSDHolder object.
* Limit Domain Admin membership and avoid unnecessary privileged accounts.
* Use dedicated administrative accounts instead of everyday user accounts.
* Enable Directory Service Changes auditing.
* Monitor modifications to AdminSDHolder and other privileged directory objects.
* Regularly review protected group memberships.
* Investigate unexpected `adminCount = 1` accounts.
* Maintain a known-good baseline of privileged object ACLs.
* Review privileged account permissions and remove unnecessary access.

Most importantly, remember that fixing the permissions on an affected protected account is not enough if the AdminSDHolder object itself has been compromised.

You must investigate and correct the source of the unauthorized permissions as well.

---

## Conclusion

And that's a wrap!

Today, we looked at one of the interesting mechanisms in Active Directory: **AdminSDHolder and SDProp**.

At this stage, we understand:

* What AdminSDHolder is and where it exists.
* How SDProp propagates security descriptors.
* Why Active Directory protects privileged groups and accounts.
* What `adminCount` represents.
* Why ACL inheritance is disabled on protected objects.
* How modifying the AdminSDHolder ACL can create a persistence opportunity.
* How defenders can detect and mitigate this technique.

The most important thing to remember is that AdminSDHolder was designed as a security mechanism, not as a persistence feature.

But when an attacker gains sufficient privileges to modify its security descriptor, the same mechanism intended to protect privileged accounts can be abused to distribute unauthorized permissions across protected objects.

That's what makes understanding the internal working of Active Directory so important for both Red Teamers and defenders.

---

## Further Reading

Here are some good resources to understand AdminSDHolder, SDProp, and Active Directory security descriptors in more detail:

1. https://netwrix.com/en/resources/blog/adminsdholder/
2. https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups#protected-accounts-and-groups
3. https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-descriptors
4. https://adsecurity.org/?p=1906
5. https://posts.specterops.io/certified-pre-owned-d95910965cd2

Until next time, Keep Hacking!! 🚀