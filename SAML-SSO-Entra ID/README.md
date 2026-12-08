# SAML 2.0 Single Sign-On (SSO) with Microsoft Entra ID

<img width="2560" height="640" alt="image" src="https://github.com/user-attachments/assets/9b9e5825-3c3f-4031-ae15-3be58e928954" />


## Table of Contents

1. [Introduction](#introduction)
2. [How the Project Works](#how-the-project-works)
    - [What You Will Learn](#what-you-will-learn)
    - [What You Need for the project](#what-you-need-for-the-project)
3. [SAML Fundamentals](#saml-fundamentals)
    - [What Is SAML and What Problem Does It Solve?](#what-is-saml-and-what-problem-does-it-solve)
    - [SP-initiated vs IdP-initiated login](#sp-initiated-vs-idp-initiated-login)
    - [Bindings: how SAML messages travel](#bindings-how-saml-messages-travel)
    - [SAML vs OpenID Connect (OIDC)](#saml-vs-openid-connect-oidc)
4. [SAML Architecture](#saml-architecture)
5. [SAML Components](#saml-components)
    - [SAML Terms and Microsoft Entra Locations](#saml-terms-and-microsoft-entra-locations)
6. [SAML Request & Response: Blocks explained](#saml-request--response-blocks-explained)
    - [🔄 Login flow](#-login-flow)
    - [1️⃣ The Request: your app asks Entra "please log this user in"](#1️⃣-the-request-your-app-asks-entra-please-log-this-user-in)
    - [2️⃣ The Response: Entra answers "here is who this user is"](#2️⃣-the-response-entra-answers-here-is-who-this-user-is)
    - [✅ What your app must validate](#-what-your-app-must-validate)
7. [Full SAML Authentication Flow](#full-saml-authentication-flow)
8. [SAML SSO Setup: SAML Toolkit + Microsoft Entra ID](#saml-sso-setup-saml-toolkit--microsoft-entra-id)
    - [Links](#links)
    - [Part A: Add the SAML Toolkit app in Microsoft Entra ID](#part-a-add-the-saml-toolkit-app-in-microsoft-entra-id)
    - [Part B: Configure the SAML Toolkit website](#part-b-configure-the-saml-toolkit-website)
    - [Part C: Finish the configuration in Entra ID](#part-c-finish-the-configuration-in-entra-id)
    - [Other settings you must know](#other-settings-you-must-know)
9. [Certificates and Security](#certificates-and-security)
    - [Certificate lifecycle (default: 3 years)](#certificate-lifecycle-default-3-years)
    - [Best practices](#best-practices)
10. [Claims and Attributes](#claims-and-attributes)
    - [Default claims](#default-claims)
    - [NameID: the most important claim](#nameid-the-most-important-claim)
    - [Group claims: know the traps](#group-claims-know-the-traps)
11. [Troubleshooting SAML Request, Response, and SSO](#troubleshooting-saml-request-response-and-sso)
    - [1. Ask one question first: where did it break?](#1-ask-one-question-first-where-did-it-break)
    - [2. Toolbox](#2-toolbox)
        - [How to capture a sign-in with SAML-tracer](#how-to-capture-a-sign-in-with-saml-tracer)
    - [3. The 8-question checklist (use in this order)](#3-the-8-question-checklist-use-in-this-order)
    - [4. Troubleshooting flow](#4-troubleshooting-flow)
    - [5. Check the SAML request (AuthnRequest)](#5-check-the-saml-request-authnrequest)
    - [6. Check the SAML response](#6-check-the-saml-response)
    - [7. Common errors and fixes](#7-common-errors-and-fixes)
    - [8. Real case: SSO broke after a certificate rollover](#8-real-case-sso-broke-after-a-certificate-rollover)
12. [References and Useful Resources](#references-and-useful-resources)

---

## Introduction

This project is a hands-on implementation and deep dive into **SAML 2.0 Single Sign-On (SSO) using Microsoft Entra ID**.

The goal was to understand how SAML authentication works in an enterprise environment, from establishing trust between an Identity Provider (IdP) and a Service Provider (SP) to configuring SSO and analyzing authentication messages.

Throughout this project, I explored the SAML architecture, authentication flow, XML-based assertions, signing certificates, claims, and user attributes. I also configured a SAML Enterprise Application in Microsoft Entra ID and tested SP-initiated only. 

A major part of this project focuses on practical troubleshooting: capturing and decoding SAML messages, inspecting responses, identifying common authentication failures, and understanding how to resolve them.

This project combines hands-on configuration with practical IAM concepts that are commonly used to manage authentication and access to enterprise applications.


## How the Project Works

### What You Will Learn

By the end of this project, you will be able to:

- Explain SAML SSO and draw its architecture.
- Configure and test a SAML application in Microsoft Entra ID.
- Analyze SAML requests and responses, including NameID, claims and certificates.
- Rotate signing certificates safely.
- Troubleshoot common SAML authentication errors.

### What You Need for the project

- **Microsoft Entra ID:** A test tenant (non-production).
- **Permissions:** Cloud Application Administrator, Application Administrator, or app owner.
- **Test User:** An account assigned to the application.
- **Browser Extension:** SAML-tracer to capture SAML messages.


## SAML Fundamentals

### What Is SAML and What Problem Does It Solve?

#### The Problem

Imagine a company with 20 applications. Without SSO, employees may need 20 different usernames and passwords.

This makes logging in difficult, increases password-related issues, and makes access management harder for IT teams.

#### The Solution: SAML and Single Sign-On (SSO)

**SAML 2.0 (Security Assertion Markup Language)** is an XML-based authentication protocol commonly used to enable **Single Sign-On (SSO)**.

It allows users to sign in once through a trusted Identity Provider (IdP) and access multiple applications without entering their credentials every time.

**The key idea:** SAML is the protocol that makes this trusted communication between the Identity Provider  and Service Provider possible. It shares identity information, not passwords.

### SP-initiated vs IdP-initiated login

A SAML login can start from either side.

| | SP-initiated | IdP-initiated |
|---|---|---|
| **Where the user starts** | The app's sign-on page | My Apps, or the app's **User access URL** in Entra |
| **Does the app send an AuthnRequest?** | Yes, the app asks Entra to log the user in | No, Entra sends a response the app didn't ask for |
| **`InResponseTo` in the response** | Present, matches the request `ID` | Missing |
| **In this project** | ✅ Used | Not tested |

### Bindings: how SAML messages travel

SAML messages don't travel directly between Entra and the app. The **browser** carries them, using one of two bindings:

| Binding | How it works | In Entra |
|---|---|---|
| **HTTP-Redirect** | The message is compressed, encoded and put in the URL: `?SAMLRequest=...` | The app sends the **AuthnRequest** this way |
| **HTTP-POST** | The message is encoded and put in a hidden HTML form that the browser submits automatically | Entra sends the **Response** to the ACS URL this way |

If the app uses a binding Entra doesn't expect, sign-in fails before the user sees a Microsoft sign-in page (see **AADSTS750054** in Troubleshooting).

### SAML vs OpenID Connect (OIDC)

Microsoft Entra ID supports both protocols for single sign-on.

| | SAML 2.0 | OpenID Connect |
|---|---|---|
| **Message format** | XML | JSON |
| **Token** | XML assertion | JWT (JSON Web Token) |
| **Best for** | Enterprise and SaaS web apps, apps that only support SAML | New web apps, single-page apps, mobile apps |
| **Built on** | Its own OASIS standard | OAuth 2.0 |


## SAML Architecture


<img width="3200" height="1440" alt="image" src="https://github.com/user-attachments/assets/07fcd0ed-7bb7-4530-8478-ddb928938dbf" />



## SAML Components

SAML works like two address books and one stamped ID card. Each side records the other's URLs and IDs, and the app trusts the ID card (the assertion) only if the stamp (the signature) matches the identity provider's certificate.


<img width="2560" height="1294" alt="image" src="https://github.com/user-attachments/assets/314fbe1f-2252-4bc5-9934-ef9d0a3e0842" />



### SAML Terms and Microsoft Entra Locations

| Term | Meaning | Entra Location |
|---|---|---|
| **Entity ID** | Unique name of an app. | **Identifier (Entity ID)** = the app's ID. **Microsoft Entra Identifier** = Entra's ID. |
| **ACS URL** | App endpoint that receives the SAML response. | **Reply URL (Assertion Consumer Service URL)** |
| **Sign-on URL** | App's login start page, used for SP-initiated login. | **Sign on URL** (optional; leave empty for IdP-initiated only) |
| **Login URL** | Entra's SSO endpoint where the app sends the request. | *Set up \<app\>* → **Login URL** |
| **Logout URL** | Single Logout endpoint. | App's: **Logout Url** in *Basic SAML Configuration*. Entra's: **Logout URL** under *Set up \<app\>*. |
| **Relay State** | Remembers where the user wanted to go. | **Relay State** (optional) |
| **Metadata** | XML describing IDs, URLs, and certificates. | **Federation Metadata XML** / **App Federation Metadata URL** |
| **AuthnRequest** | App's request: "Please authenticate this user." | SAML-tracer (SP-initiated only) |
| **Assertion** | Signed XML from Entra saying who the user is. | SAML-tracer; claims under *Attributes & Claims* |


## SAML Request & Response: Blocks explained 

Each colored title marks one block of the SAML XML, followed by the exact XML and a plain-language explanation.

<picture><img alt="Envelope" src="https://img.shields.io/badge/Envelope-2563eb?style=for-the-badge"></picture>
<picture><img alt="Issuer" src="https://img.shields.io/badge/Issuer-7c3aed?style=for-the-badge"></picture>
<picture><img alt="Status" src="https://img.shields.io/badge/Status_/_AuthnStatement-16a34a?style=for-the-badge"></picture>
<picture><img alt="Assertion" src="https://img.shields.io/badge/Assertion-ea580c?style=for-the-badge"></picture>
<picture><img alt="Signature" src="https://img.shields.io/badge/Signature-db2777?style=for-the-badge"></picture>
<picture><img alt="Subject" src="https://img.shields.io/badge/Subject-0891b2?style=for-the-badge"></picture>
<picture><img alt="Conditions" src="https://img.shields.io/badge/Conditions-ca8a04?style=for-the-badge"></picture>
<picture><img alt="AttributeStatement" src="https://img.shields.io/badge/AttributeStatement-dc2626?style=for-the-badge"></picture>

## 🔄 Login flow

```mermaid
sequenceDiagram
    participant U as User
    participant A as App (Service Provider)
    participant E as Entra ID (Identity Provider)
    U->>A: 1. Opens the app
    A->>E: 2. AuthnRequest ("please log this user in")
    E->>U: 3. Sign-in page
    U->>E: Enters credentials
    E->>A: 4. Response + signed Assertion (sent to the ACS URL)
    A->>A: 5. Validates signature, audience, time window
    A->>U: Logged in
```

---

# 1️⃣ The Request: your app asks Entra "please log this user in"

<picture><img alt="Request envelope opening" src="https://img.shields.io/badge/Request_envelope_(opening)-2563eb?style=for-the-badge"></picture>

```xml
<samlp:AuthnRequest
    xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    ID="_a1b2c3"
    Version="2.0"
    IssueInstant="2026-11-12T10:00:00Z"
    Destination="https://login.microsoftonline.com/{tenant-id}/saml2"
    AssertionConsumerServiceURL="https://app.contoso.com/saml/acs">
```

> The outer wrapper of the whole message.
> - `ID` is a unique number for this request.
> - `IssueInstant` is when it was created.
> - `Destination` is where it is sent (your Entra tenant).
> - `AssertionConsumerServiceURL` (ACS) is the address on your app where Entra should send the answer back.

<picture><img alt="Issuer who is asking" src="https://img.shields.io/badge/Issuer_--_who_is_asking-7c3aed?style=for-the-badge"></picture>

```xml
  <saml:Issuer xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion">
    https://app.contoso.com/metadata
  </saml:Issuer>
```

> Your app's identity (the Entity ID). Entra uses it to find which Enterprise Application this request belongs to. It must match the **Identifier** configured in Entra.

<picture><img alt="NameIDPolicy" src="https://img.shields.io/badge/NameIDPolicy_--_how_to_call_the_user-16a34a?style=for-the-badge"></picture>

```xml
  <samlp:NameIDPolicy
      Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress"
      AllowCreate="true"/>
```

> Asks Entra to identify the user by **email address**. `AllowCreate="true"` means Entra may create a new identifier if needed.

<picture><img alt="Request envelope closing" src="https://img.shields.io/badge/Request_envelope_(closing)-2563eb?style=for-the-badge"></picture>

```xml
</samlp:AuthnRequest>
```

> Closes the wrapper. End of the request.

---

# 2️⃣ The Response: Entra answers "here is who this user is"

<picture><img alt="Response envelope opening" src="https://img.shields.io/badge/Response_envelope_(opening)-2563eb?style=for-the-badge"></picture>

```xml
<samlp:Response
    xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    xmlns="urn:oasis:names:tc:SAML:2.0:assertion"
    ID="_r4s5t6"
    Version="2.0"
    IssueInstant="2026-11-12T10:00:18Z"
    Destination="https://app.contoso.com/saml/acs"
    InResponseTo="_a1b2c3">
```

> The outer wrapper of the answer.
> - `InResponseTo="_a1b2c3"` links it to your request's `ID`, so you know it is the reply to *your* request.
> - `Destination` must be your ACS URL.

<picture><img alt="Issuer who is answering" src="https://img.shields.io/badge/Issuer_--_who_is_answering-7c3aed?style=for-the-badge"></picture>

```xml
  <Issuer>https://sts.windows.net/{tenant-id}/</Issuer>
```

> The identity provider, here your Entra tenant. Your app should check it matches the Entra Identifier it trusts.

<picture><img alt="Status did it work" src="https://img.shields.io/badge/Status_--_did_it_work%3F-16a34a?style=for-the-badge"></picture>

```xml
  <samlp:Status>
    <samlp:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success"/>
  </samlp:Status>
```

> The result of the login. `Success` means the user authenticated. Anything else means failure, so do **not** log the user in.

<picture><img alt="Assertion opening" src="https://img.shields.io/badge/Assertion_(opening)_--_the_actual_proof-ea580c?style=for-the-badge"></picture>

```xml
  <Assertion ID="_x9y8z7" IssueInstant="2026-11-12T10:00:18Z" Version="2.0">
```

> The core of SAML. The assertion is the "ID card" Entra issues about the user. Everything from here to the closing `</Assertion>` is the trusted statement. It has its own ID, which the signature below points to.

<picture><img alt="Issuer inside assertion" src="https://img.shields.io/badge/Issuer_(inside_assertion)-7c3aed?style=for-the-badge"></picture>

```xml
    <Issuer>https://sts.windows.net/{tenant-id}/</Issuer>
```

> Repeats who issued the assertion itself.

<picture><img alt="Signature" src="https://img.shields.io/badge/Signature_--_the_tamper--proof_seal-db2777?style=for-the-badge"></picture>

```xml
    <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
      <ds:SignedInfo>
        <ds:CanonicalizationMethod Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/>
        <ds:SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
        <ds:Reference URI="#_x9y8z7">
          <ds:Transforms>
            <ds:Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/>
            <ds:Transform Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/>
          </ds:Transforms>
          <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
          <ds:DigestValue>{base64-digest-of-assertion}</ds:DigestValue>
        </ds:Reference>
      </ds:SignedInfo>
      <ds:SignatureValue>{base64-rsa-signature}</ds:SignatureValue>
      <ds:KeyInfo>
        <ds:X509Data>
          <ds:X509Certificate>{base64-idp-signing-certificate}</ds:X509Certificate>
        </ds:X509Data>
      </ds:KeyInfo>
    </ds:Signature>
```

> Entra signs the assertion with its private key.
> - `SignedInfo` says how (RSA-SHA256) and what was signed (`URI="#_x9y8z7"` = this assertion).
> - `DigestValue` is a fingerprint of the content.
> - `SignatureValue` is the signature itself.
> - `X509Certificate` is Entra's public certificate.
>
> Your app verifies this against the certificate you downloaded from Entra. If it fails, **reject the login**.

<picture><img alt="Subject who is this about" src="https://img.shields.io/badge/Subject_--_who_is_this_about-0891b2?style=for-the-badge"></picture>

```xml
    <Subject>
      <NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">
        user@contoso.com
      </NameID>
      <SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
        <SubjectConfirmationData
            InResponseTo="_a1b2c3"
            NotOnOrAfter="2026-11-12T11:00:18Z"
            Recipient="https://app.contoso.com/saml/acs"/>
      </SubjectConfirmation>
    </Subject>
```

> `NameID` is the user's unique identifier (the email). `SubjectConfirmation` with `bearer` means whoever holds this message can use it, so it must go only to the right place:
> - `Recipient` must be your ACS URL.
> - `InResponseTo` must match your request.
> - It expires at `NotOnOrAfter`.

<picture><img alt="Conditions" src="https://img.shields.io/badge/Conditions_--_when_and_for_whom_it_is_valid-ca8a04?style=for-the-badge"></picture>

```xml
    <Conditions NotBefore="2026-11-12T09:55:18Z"
                NotOnOrAfter="2026-11-12T11:00:18Z">
      <AudienceRestriction>
        <Audience>https://app.contoso.com/metadata</Audience>
      </AudienceRestriction>
    </Conditions>
```

> The assertion is only valid between `NotBefore` and `NotOnOrAfter` (a time window). `Audience` says it is meant only for your app. Your app must reject it if the time is outside the window or the audience is not its own Entity ID.

<picture><img alt="AttributeStatement" src="https://img.shields.io/badge/AttributeStatement_--_the_user's_details_(claims)-dc2626?style=for-the-badge"></picture>

```xml
    <AttributeStatement>
      <Attribute Name="http://schemas.microsoft.com/identity/claims/tenantid">
        <AttributeValue>{tenant-id}</AttributeValue>
      </Attribute>
      <Attribute Name="http://schemas.microsoft.com/identity/claims/objectidentifier">
        <AttributeValue>{user-object-id}</AttributeValue>
      </Attribute>
      <Attribute Name="http://schemas.microsoft.com/identity/claims/displayname">
        <AttributeValue>Demo User</AttributeValue>
      </Attribute>
      <Attribute Name="http://schemas.microsoft.com/identity/claims/identityprovider">
        <AttributeValue>https://sts.windows.net/{tenant-id}/</AttributeValue>
      </Attribute>
      <Attribute Name="http://schemas.microsoft.com/claims/authnmethodsreferences">
        <AttributeValue>http://schemas.microsoft.com/ws/2008/06/identity/authenticationmethod/password</AttributeValue>
      </Attribute>
      <Attribute Name="http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name">
        <AttributeValue>user@contoso.com</AttributeValue>
      </Attribute>
    </AttributeStatement>
```

> Extra facts about the user, called claims. Here: tenant ID, user object ID, display name, identity provider, how they signed in, and username. Your app reads these to create the session or user profile. You can add more (groups, roles, first and last name) in Entra under *Attributes & Claims*.

<picture><img alt="AuthnStatement" src="https://img.shields.io/badge/AuthnStatement_--_how_and_when_they_logged_in-16a34a?style=for-the-badge"></picture>

```xml
    <AuthnStatement AuthnInstant="2026-11-12T10:00:16Z" SessionIndex="_x9y8z7">
      <AuthnContext>
        <AuthnContextClassRef>urn:oasis:names:tc:SAML:2.0:ac:classes:Password</AuthnContextClassRef>
      </AuthnContext>
    </AuthnStatement>
```

> `AuthnInstant` is the exact time the user signed in. `AuthnContext` says the method was a **password**. `SessionIndex` identifies this login session, which is useful for single logout.

<picture><img alt="Assertion closing" src="https://img.shields.io/badge/Assertion_(closing)-ea580c?style=for-the-badge"></picture>

```xml
  </Assertion>
```

> End of the assertion.

<picture><img alt="Response envelope closing" src="https://img.shields.io/badge/Response_envelope_(closing)-2563eb?style=for-the-badge"></picture>

```xml
</samlp:Response>
```

> End of the response. Your app now has everything it needs to log the user in.

---

## ✅ What your app must validate

| Check | Where in the XML |
|---|---|
| Login succeeded | `StatusCode` is `Success` |
| Sent by the right IdP | `Issuer` matches your Entra tenant |
| Not tampered with | `Signature` verifies with Entra's certificate |
| Reply to *my* request | `InResponseTo` matches the request `ID` |
| Sent to the right place | `Recipient` / `Destination` equal your ACS URL |
| Meant for my app | `Audience` equals your Entity ID |
| Still valid | Current time is inside `NotBefore` and `NotOnOrAfter` |


## Full SAML Authentication Flow


<img width="1344" height="896" alt="image" src="https://github.com/user-attachments/assets/8b0de950-b808-4e46-923f-92d68c35ee8f" />

---

<img width="1280" height="660" alt="Animated SP-initiated SAML login flow with Microsoft Entra ID" src="images/saml-login-live.svg" />


## SAML SSO Setup: SAML Toolkit + Microsoft Entra ID

 
A simple step-by-step guide to configuring SAML single sign-on between Microsoft Entra ID and the SAML Toolkit app.
 
### Links
 
- SAML Toolkit app: https://samltoolkit.azurewebsites.net/
- Microsoft tutorial: https://learn.microsoft.com/en-us/entra/identity/saas-apps/saml-toolkit-tutorial
 
> [!NOTE]
> Before you start, check [What You Need for the project](#what-you-need-for-the-project).
 
---
 
### Part A: Add the SAML Toolkit app in Microsoft Entra ID
 
#### Step 1: Open Enterprise applications
 
1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a **Cloud Application Administrator**.
2. Go to **Entra ID**, then **Enterprise apps**.
 
#### Step 2: Add the app from the gallery
 
1. Click **New application**.
2. In the search box, type **SAML Toolkit**.
3. Select **Microsoft Entra SAML Toolkit** from the results.
4. Give it a name if you want, then click **Create**.
 
#### Step 3: Assign your user
 
1. Open the new app, then go to **Users and groups**.
2. Click **Add user/group**, select your test user, then click **Assign**.
 
#### Step 4: Open the SAML settings
 
1. In the app, go to **Single sign-on**.
2. Select **SAML** as the method.
3. Keep this page open. You will copy values from it in Part B.
 
---
 
### Part B: Configure the SAML Toolkit website
 
#### Step 5: Create a user in the SAML Toolkit website
 
1. Go to https://samltoolkit.azurewebsites.net/
2. Register a new account.
3. Use the **same email/UPN as your Entra ID user** (it must match exactly).
 
#### Step 6: Create a SAML configuration in the SAML Toolkit
 
In the toolkit, click **Create** to add a new SAML configuration. Paste in these **4 values from Entra ID**:
 
| Field in SAML Toolkit | Where it comes from in Entra ID |
|---|---|
| **Login URL** | Entra ID app, Set up section |
| **Microsoft Entra Identifier** | Entra ID app, Set up section |
| **Logout URL** | Entra ID app, Set up section |
| **Certificate (Base64 / RAW)** | Entra ID app, SAML Signing Certificate, download **Certificate (Base64)** |
 
#### Step 7: Copy the 3 values the toolkit gives back
 
After saving, the toolkit generates values specific to your configuration:
 
1. **SP-Initiated Login URL** (Sign-on URL)
2. **ACS URL** (Reply URL / Assertion Consumer Service)
3. **Entity ID** (Identifier)
 
---
 
### Part C: Finish the configuration in Entra ID
 
#### Step 8: Paste the toolkit values into the Entra ID app
 
Back in **Single sign-on**, then **SAML**, then **Basic SAML Configuration**, click **Edit** and enter:
 
| Toolkit value | Entra ID field |
|---|---|
| **Entity ID** | Identifier (Entity ID) |
| **ACS URL** | Reply URL (Assertion Consumer Service URL) |
| **SP-Initiated Login URL** | Sign-on URL |
 
Click **Save**.
 
#### Step 9: Test
 
1. Click **Test** under Single sign-on, use the SP-initiated login URL, or open the app's tile in **My Apps**.
2. Sign in with your Entra ID account. You should land in the SAML Toolkit app logged in.

 
> [!TIP]
> Every test option here runs **SP-initiated**, because a **Sign on URL** is set.
 
> [!IMPORTANT]
> The tutorial doesn't describe the **Attributes & Claims** step, so the default claims are used.
 
---

### Other settings you must know
- Properties > Assignment required? If Yes, only assigned users and groups can sign in; others get AADSTS50105. If No, any user in the tenant can sign in.
- Properties > User access URL: the link for IdP-initiated sign-in (what My Apps uses).
- Conditional Access: apply MFA, device or location rules to this app (this is where security teams get real value).
- Gallery apps: use the configuration guide link for app-side steps. Each app is a little different.
- You can update SSO values later (e.g. a new Reply URL); changing them on one side only breaks login.

 
## Certificates and Security

Entra signs the assertion with a private key (stays inside Entra). The app checks the signature with the matching public certificate (which you gave to the app). If the signature is wrong or the certificate is not the one the app expects, the app rejects the login.

### Certificate lifecycle (default: 3 years)
 
SAML signing certificates in Microsoft Entra ID are valid for **3 years** by default.
 
| Time | Event |
|---|---|
| Day 0 | Certificate created |
| 60 days before expiry | Email reminder |
| 30 days before expiry | Email reminder |
| 7 days before expiry | Email reminder |
| Day 1095 | Certificate expires |
 
#### Rollover steps (before expiry)
 
1. **Create** a new certificate in Entra: *SAML Certificates* > *Edit* > *New Certificate*. Do not activate it yet.
2. **Upload** the new public certificate to the app (the Base64 file or the new metadata). If the app supports two certificates, keep both during the change.
3. **Activate** the new certificate in Entra and click *Save*.
4. **Test** sign-in right away (SP-initiated, and IdP-initiated if your app supports it).
5. **Remove** the old certificate once everything works.

> [!TIP]
> See a real rollover that went wrong, and how it was fixed: [Troubleshooting section 8](#8-real-case-sso-broke-after-a-certificate-rollover).
 
---
 
### Best practices
 
- Monitor certificate expiry and renew early.
- Test rollover in a non-production environment.
- Keep multiple certificates during rollover (if supported).
- Monitor sign-in and SAML logs for anomalies.
 
---
 
> [!WARNING]
> If the certificate expires and is not rolled over, SAML SSO will stop working.


## Claims and Attributes


### Default claims
 
When you configure SAML SSO for an enterprise app, Entra sends these claims by default:
 
| Claim | Default source | Claim name (URI) |
|---|---|---|
| Unique User Identifier (NameID) | `user.userprincipalname` | *(sent as the `<Subject>`, not as an attribute)* |
| emailaddress | `user.mail` | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress` |
| givenname | `user.givenname` | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname` |
| surname | `user.surname` | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname` |
| name | `user.userprincipalname` | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name` |
 
> [!NOTE]
> Other claims, such as department or groups, are **not** sent unless you add them.
 
---
 
### NameID: the most important claim
 
The app uses **NameID** to find the right account. If the value or format is wrong, the user gets the wrong account or no account at all.
 
**Where to edit it:** **Attributes & Claims** > **Unique User Identifier (Name ID)**.
 
- **Source attribute:** UPN, email, employee ID, and so on.
- **Format:** `Default`, `Persistent`, `Email address`, `Unspecified` or `Windows domain qualified name`.
 
> [!NOTE]
> **Transient** NameID is supported, but it doesn't appear in the dropdown and you can't configure it in Entra. The app has to request it.
 
**How Entra picks the format:**
 
1. If the app's `AuthnRequest` contains a `NameIDPolicy` with a format, Entra uses **that** format.
2. If there is no `NameIDPolicy`, Entra uses the format **you configured**.
3. If you didn't configure one, Entra uses the default format for the selected source attribute.
 
> [!TIP]
> **Rule of thumb:** send the identifier the app already stores for that user. Ask the app admin what it matches on: email, UPN or employee ID.
 
---

> [!IMPORTANT]
> Claim names must match **exactly** what the app expects, including the namespace. The name doesn't have to be a URI. If the app wants one, set the **Namespace** field.
 
---
 
### Group claims: know the traps
 
- **Object IDs, not names.** By default, Entra sends group **object IDs**, not group names, so you map the IDs to roles in the app. Names are only available in two cases:
  - `sAMAccountName` formats work only for groups **synced from on-premises AD**.
  - **Cloud-only group display names** work only for groups **assigned to the application**.
- **Group limit (overage).** A SAML token can carry at most **150 groups**, and nested groups count. If a user is in more, Entra leaves the group list out and sends a link to Microsoft Graph instead (`http://schemas.microsoft.com/claims/groups.link`).
  - **Fix:** emit only **Groups assigned to the application**.
- **Prefer app roles.** For clean authorization, use **app roles** and a **roles** claim instead of sending all of a user's groups.
 
---
 

## Troubleshooting SAML Request, Response, and SSO

### 1. Ask one question first: where did it break?
 
There are only four places.

<img width="1280" height="660" alt="Animated troubleshooting map: where a SAML login breaks, zones A to D" src="images/saml-troubleshooting-zones.svg" />

| Zone | Symptom | Think about |
|---|---|---|
| ![Zone A](https://img.shields.io/badge/A-Before_Entra_sign--in-2563eb?style=flat-square) | Error page, no Microsoft sign-in | Identifier, Reply URL, request format, binding |
| ![Zone B](https://img.shields.io/badge/B-At_Entra_sign--in-7c3aed?style=flat-square) | Entra shows an AADSTS error after sign-in | User assignment, Conditional Access, tenant, sign-in logs |
| ![Zone C](https://img.shields.io/badge/C-In_transit-ca8a04?style=flat-square) | Entra OK but the app never gets the response | Reply URL, Sign-on URL, SP-initiated support, binding |
| ![Zone D](https://img.shields.io/badge/D-At_the_app-dc2626?style=flat-square) | App shows its own error or wrong account | Certificate, time, Audience, NameID, claims |
 
---
 
### 2. Toolbox
 
| Tool | Use it for |
|---|---|
| **Test this application** (Single sign-on page) | Quick test. If it fails, paste the error in *Resolving Errors* and click **Get resolution guidance**. |
| **My Apps Secure Sign-in Extension** (Microsoft, Chrome and Edge) | Captures the SAML request and response for you and shows resolution guidance on the *Test single sign-on* page. |
| **SAML-tracer** (browser extension) | See the real SAMLRequest and SAMLResponse. Check NameID, Audience, times, and claims. |
| **Entra sign-in logs** | Find the failed attempt by user and app. Read the error code and failure reason. |
| **Your decode script** | Read a captured SAML message offline. |
| **Vendor / app logs** | The app often says exactly which validation failed. |

#### How to capture a sign-in with SAML-tracer

SAML-tracer is a free browser extension that shows the SAML messages passing through your browser. Use it for any SAML problem: without it, you can't see what the app and Entra actually sent.

1. **Install it.** Add **SAML-tracer** from the Chrome Web Store (also works in Edge) or from Firefox Add-ons.
2. **Prepare a clean browser.** Close other tabs. The tracer records *everything* the browser sends, not only SAML.
3. **Open the tracer.** Click the SAML-tracer icon in the toolbar. It opens in its own window. Keep that window open.
4. **Clear old traffic.** Click **Clear** so you only capture this test.
5. **Reproduce the problem.** In the browser, open the app's sign-on URL and sign in until you see the error.
6. **Find the SAML lines.** SAML messages are marked with an orange **SAML** label:
   - the **GET** to `login.microsoftonline.com/.../saml2` carries the **AuthnRequest** (app → Entra)
   - the **POST** to the app's ACS URL carries the **SAML Response** (Entra → app)
7. **Read them.** Click a line, then open the **SAML** tab at the bottom to see the decoded XML.
8. **Export (optional).** Click **Export** to save the capture as a file, for example to share with a vendor.

> [!WARNING]
> An export can contain sign-in tokens and cookies from **every** site the browser talked to during the capture. Before sharing one, remove everything except the SAML lines, and never commit an export to a public repo.
 
---
 
### 3. The 8-question checklist (use in this order)
 
1. Is the **Identifier (Entity ID)** exactly the same on both sides?
2. Is the **Reply URL** exactly the app's ACS URL (https, path, case)?
3. Is the **user assigned** (directly, or through a group that is assigned directly; nested groups don't count)?
4. Does the app use the **current certificate**, and is it unexpired?
5. Are the **clocks** in sync?
6. Is the **NameID** value and format what the app expects?
7. Are the **claim names** right (and groups/roles arriving)?
8. Is the **binding / initiation type** supported (SP-initiated vs IdP-initiated)?
 
---
 
### 4. Troubleshooting flow
 
1. **Start SSO** (SP-initiated from the app, or IdP-initiated from My Apps) with SAML-tracer running.
2. **Find the error.** Note the page error, the **AADSTS code**, and the Entra sign-in log entry.
3. **Check the request** (AuthnRequest, SP-initiated only).
4. **Check the response** (the assertion posted to the ACS URL).
5. **Fix the mismatch**, then test again in a new private window.
 
---
 
### 5. Check the SAML request (AuthnRequest)
 
| Check | Should be |
|---|---|
| **Issuer** | Same as **Identifier (Entity ID)** in Entra. |
| **AssertionConsumerServiceURL** | Same as a **Reply URL** in Entra. |
| **Destination** | Entra login URL for your tenant. |
| **NameIDPolicy** | Format the app expects (or let Entra decide). |

> [!TIP]
> **Spot the bug:** the app sends an ACS URL that isn't in Entra's Reply URL list, so Entra returns **AADSTS50011**.

```diff
  <samlp:AuthnRequest ...
-     AssertionConsumerServiceURL="http://app.contoso.com/saml/acs">
+     AssertionConsumerServiceURL="https://app.contoso.com/saml/acs">
```
 
---
 
### 6. Check the SAML response
 
| Check | Should be |
|---|---|
| **Status** | `urn:oasis:names:tc:SAML:2.0:status:Success` |
| **Issuer** | `https://sts.windows.net/{tenant-id}/` matching the app's trusted IdP setting. |
| **Signature** | Signed, and the app has the **current public certificate**. |
| **Audience** | Same as the app's Entity ID. |
| **Recipient / Destination** | Same as the app's ACS URL. |
| **NotBefore / NotOnOrAfter** | Current time is inside the window (watch for clock differences). |
| **InResponseTo** | Matches the request ID (SP-initiated only). |
| **NameID** | Present, and matches the user in the app. |
| **Attributes** | All expected claims present (email, name, groups). |

> [!TIP]
> **Spot the bug:** the Identifier in Entra has a trailing slash, so the `Audience` doesn't match the app's Entity ID and the app rejects the assertion.

```diff
  <AudienceRestriction>
-   <Audience>https://app.contoso.com/metadata/</Audience>
+   <Audience>https://app.contoso.com/metadata</Audience>
  </AudienceRestriction>
```
 
---
 
### 7. Common errors and fixes

Click an error to see the cause and the fix.

**![Zone A](https://img.shields.io/badge/Zone_A-Before_Entra_sign--in-2563eb?style=flat-square)**

<details>
<summary><b>AADSTS50011</b> Reply URL does not match</summary>

- **Likely cause:** ACS URL sent by the app is not in Entra.
- **Fix:** Add the exact URL under **Reply URL**.

</details>

<details>
<summary><b>AADSTS700016</b> Application not found</summary>

- **Likely cause:** Issuer sent by the app does not match the Entra Identifier, or the request went to the wrong tenant.
- **Fix:** Make both Entity IDs identical, and check the tenant in the Login URL.

</details>

<details>
<summary><b>AADSTS75005</b> Request not valid SAML</summary>

- **Likely cause:** Malformed AuthnRequest (missing required fields or wrong encoding).
- **Fix:** Capture the request with SAML-tracer and send it to the app vendor to check against Entra's SAML support.

</details>

<details>
<summary><b>AADSTS75008</b> Unexpected destination</summary>

- **Likely cause:** Request sent to the wrong Entra endpoint.
- **Fix:** Use the correct Login URL for your tenant.

</details>

<details>
<summary><b>AADSTS750054</b> SAMLRequest not present</summary>

- **Likely cause:** The app sends the request with the wrong binding. With HTTP Redirect binding, the SAMLRequest must be in the URL query string.
- **Fix:** Set the app to the binding that matches the Entra Login URL it uses.

</details>

**![Zone B](https://img.shields.io/badge/Zone_B-At_Entra_sign--in-7c3aed?style=flat-square)**

<details>
<summary><b>AADSTS50105</b> User not assigned</summary>

- **Likely cause:** User or group not assigned to the app. Nested groups don't count.
- **Fix:** Add the user, or a group they are a direct member of, under **Users and groups**.

</details>

<details>
<summary><b>AADSTS75011</b> Authentication method mismatch</summary>

- **Likely cause:** App requests a method the user did not use.
- **Fix:** Adjust the app's requested authentication context.

</details>

<details>
<summary><b>AADSTS53003</b> Blocked by Conditional Access</summary>

- **Likely cause:** A Conditional Access policy blocks sign-in to this app.
- **Fix:** Check which policy applied in the Entra sign-in logs, then adjust the policy or the user's conditions.

</details>

<details>
<summary><b>AADSTS50003</b> Missing signing key</summary>

- **Likely cause:** No active SAML signing certificate on the app.
- **Fix:** Create or activate a certificate under **SAML Certificates**.

</details>

**![Zone C](https://img.shields.io/badge/Zone_C-In_transit-ca8a04?style=flat-square)**

<details>
<summary><b>Login loop</b></summary>

- **Likely cause:** Wrong ACS URL, cookies, or session problem.
- **Fix:** Check the ACS URL and test in a private window.

</details>

**![Zone D](https://img.shields.io/badge/Zone_D-At_the_app-dc2626?style=flat-square)**

<details>
<summary>App says <b>invalid signature</b></summary>

- **Likely cause:** App has an old or wrong certificate, or expects a different signing option (response, assertion, or both).
- **Fix:** Upload the current Base64 certificate or metadata, and match the **Signing Option** to what the app expects.

</details>

<details>
<summary>App says <b>assertion expired</b></summary>

- **Likely cause:** Clock difference or slow processing.
- **Fix:** Sync server time (NTP).

</details>

<details>
<summary>User logs in but <b>gets no access</b></summary>

- **Likely cause:** NameID or claim does not match the app user.
- **Fix:** Fix the NameID or claim mapping.

</details>

<details>
<summary><b>Groups missing</b> or shown as IDs</summary>

- **Likely cause:** Groups are sent as object IDs by default.
- **Fix:** Use object IDs in the app, or change the group claim.

</details>


---

### 8. Real case: SSO broke after a certificate rollover

> [!NOTE]
> I broke this on purpose to practise troubleshooting. These are the real steps I used to scope the problem, narrow it down, and prove the cause. User names and tenant IDs are replaced with placeholders.

**What happened:** I followed the [rollover steps](#rollover-steps-before-expiry) and activated a new signing certificate in Entra. On the next sign-in, the user signed in to Microsoft without any problem, then the app showed only this:

```text
Error.
An error occurred while processing your request.
```

There was no AADSTS code and no clue in the message. Here is how I found the cause.

All captures below were taken with SAML-tracer (see [How to capture a sign-in with SAML-tracer](#how-to-capture-a-sign-in-with-saml-tracer)).

```mermaid
flowchart LR
    S["App error<br/>after sign-in"] --> Z["1. Scope<br/>Which zone?"]
    Z --> R["2. Narrow<br/>Check the response"]
    R --> U["3. One user<br/>or everyone?"]
    U --> W["4. What<br/>changed?"]
    W --> P["5. Prove it<br/>Compare thumbprints"]
    P --> F["Root cause<br/>+ fix"]
    classDef step fill:#1F6FE0,color:#fff,stroke:#1F6FE0
    classDef done fill:#1E8E5A,color:#fff,stroke:#1E8E5A
    class Z,R,U,W,P step
    class F done
```

#### Step 1: Scope it. Where did it break?

| Question | Answer | What it rules out |
|---|---|---|
| Did the Microsoft sign-in page appear? | Yes | ![A](https://img.shields.io/badge/Zone_A-2563eb?style=flat-square) The request was accepted |
| Did Entra show an AADSTS error? | No | ![B](https://img.shields.io/badge/Zone_B-7c3aed?style=flat-square) Entra signed the user in |
| Did the response reach the app? | Yes, SAML-tracer shows a POST to the app's ACS URL | ![C](https://img.shields.io/badge/Zone_C-ca8a04?style=flat-square) Nothing was lost on the way |
| Who showed the error? | The app | ➡️ ![D](https://img.shields.io/badge/Zone_D-dc2626?style=flat-square) **The app rejected the response** |

In 4 questions, the problem went from "SSO is broken" to "the app doesn't accept what Entra sent".

#### Step 2: Narrow it. Check the response field by field

I opened the POST to the ACS URL in SAML-tracer and checked the response against the request:

| Check | Found | OK? |
|---|---|---|
| Status | `urn:oasis:names:tc:SAML:2.0:status:Success` | ✅ |
| InResponseTo | Same as the AuthnRequest `ID` | ✅ |
| Destination / Recipient | Same as the ACS URL in the request | ✅ |
| Audience | Same as the app's Entity ID | ✅ |
| NotBefore / NotOnOrAfter | Response arrived inside the window | ✅ |
| NameID | Present, in `emailAddress` format | ✅ |
| **Signature** | Signed. But does the app trust this certificate? | ❓ |

Everything I could read was correct. The only thing left was the one check the app does on its own: **verifying the signature**.

#### Step 3: One user or everyone?

I signed in with a second test user and got the same error. So it wasn't the user's account or claims. It was the **configuration**.

#### Step 4: What changed?

SSO worked before. The only change was the **new signing certificate**. That matched the open question from Step 2.

#### Step 5: Prove it. Compare the certificates

**Find the certificate in the response.** Entra puts the public certificate it signed with inside the signature:

```text
Assertion
 └─ Signature
     └─ KeyInfo
         └─ X509Data
             └─ X509Certificate   ← this long text is the certificate
```

```xml
<KeyInfo>
  <X509Data>
    <X509Certificate>MIIC8DCCAdigAwIBAgIQLKkb2Gh...Ni30y+001L</X509Certificate>
  </X509Data>
</KeyInfo>
```

**Get its thumbprint.** A thumbprint is a certificate's unique ID, and it's the easiest way to compare certificates:

1. Copy the `X509Certificate` text into a file called `response-cert.cer`, between these two lines:
   ```text
   -----BEGIN CERTIFICATE-----
   MIIC8DCCAdigAwIBAgIQLKkb2Gh...Ni30y+001L
   -----END CERTIFICATE-----
   ```
2. Read the thumbprint:
   - **macOS:** select the file in Finder, press **Space**, open **Details**, and find **SHA-1** under **Fingerprints**.
   - **Windows:** double-click the file, open the **Details** tab, and find **Thumbprint**.
   - **Terminal:** `openssl x509 -in response-cert.cer -noout -fingerprint -sha1`

**Compare all three:**

| Certificate | Created | Thumbprint (SHA-1) | |
|---|---|---|---|
| In the SAML response (what Entra signed with) | 8 Dec 2026 | `6579BFC4…BA82F3` | |
| Active in Entra (SAML Certificates) | 8 Dec 2026 | `6579BFC4…BA82F3` | ✅ match |
| Uploaded to the app | **6 Dec 2026** | `26999FBF…F0B55C` | ❌ **old certificate** |

**Root cause:** Entra signed with the new certificate, but the app still had the old one, so it couldn't verify the signature. The two downloads from Entra had almost the same file name (`..._4.cer` and `..._5.cer`), and I had uploaded the old one.

> [!IMPORTANT]
> The SAML Toolkit had **two configurations**, each with its own certificate. Only the one that Entra's **Reply URL** points to is used for sign-in. Always update the configuration your ACS URL ends with.

#### The fix

1. In Entra, download **Certificate (Raw)** from the certificate marked **Active**.
2. Check the file before uploading it: the thumbprint and date must match the active certificate.
3. Upload it to the app's configuration that the Reply URL points to.
4. Test in a new private window. ✅ Sign-in worked.
5. Delete the old certificate in Entra once everything works.

#### Lessons

| Lesson | Why it matters |
|---|---|
| **Scope first: find the zone** | 4 quick questions cut the problem down to one place |
| **Read the response, don't guess** | Proved Entra's side was right before touching anything |
| **Test a second user** | Separates user problems from configuration problems |
| **Ask what changed** | The last change is usually the cause |
| **Compare thumbprints, not file names** | File names lie. Thumbprints don't |
| **Keep a way back** | Making the old certificate active again in Entra restores sign-in in seconds while you fix the app |


## References and Useful Resources
- [Customize SAML token claims](https://learn.microsoft.com/entra/identity-platform/saml-claims-customization)
- [SAML token claims reference](https://learn.microsoft.com/entra/identity-platform/reference-saml-tokens)
- [Configure group claims for applications](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-fed-group-claims)
- [Claims customization using app roles](https://learn.microsoft.com/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft Entra SSO integration with Microsoft Entra SAML Toolkit](https://learn.microsoft.com/entra/identity/saas-apps/saml-toolkit-tutorial)
  
