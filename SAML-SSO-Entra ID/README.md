# SAML 2.0 Single Sign-On (SSO) with Microsoft Entra ID

<img width="2560" height="640" alt="image" src="https://github.com/user-attachments/assets/c1f6cb39-6b36-4eb3-9b02-b2f8dfb2153c" />


## Table of Contents

1. [Introduction](#introduction)
2. [Technologies Used](#technologies-used)
3. [How the Project Works](#how-the-project-works)
4. [SAML Fundamentals](#saml-fundamentals)
5. [SAML Architecture](#saml-architecture)
6. [SAML Components](#saml-components)
7. [Anatomy of a SAML Response](#anatomy-of-a-saml-response)
8. [Full SAML Authentication Flow](#saml-authentication-flow)
9. [SAML Configuration in Microsoft Entra ID](#saml-configuration-in-microsoft-entra-id)
10. [Certificates and Security](#certificates-and-security)
11. [Claims and Attributes](#claims-and-attributes)
12. [The Fun Part: SAML Troubleshooting](#the-fun-part-saml-troubleshooting)
13. [SAML Analysis Demo (Video)](#saml-analysis-demo-video)
14. [References and Useful Resources](#references-and-useful-resources)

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



## SAML Architecture

<img width="3200" height="1440" alt="image" src="https://github.com/user-attachments/assets/2fe88e0a-ed2f-4802-9d7d-c429ec1259a0" />


## SAML Components

SAML works like two address books and one stamped ID card. Each side records the other's URLs and IDs, and the app trusts the ID card (the assertion) only if the stamp (the signature) matches the identity provider's certificate.

<img width="1278" height="646" alt="Service Provider (app)" src="https://github.com/user-attachments/assets/8d37fd50-812b-4cb4-9ed1-66263dd78b61" />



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


## SAML Request & Response 

# 🔐 SAML SSO with Microsoft Entra ID: Blocks Explained

Each colored title marks one block of the SAML XML, followed by the exact XML and a plain-language explanation.

![Envelope](https://img.shields.io/badge/Envelope-2563eb?style=for-the-badge)
![Issuer](https://img.shields.io/badge/Issuer-7c3aed?style=for-the-badge)
![Status](https://img.shields.io/badge/Status_/_AuthnStatement-16a34a?style=for-the-badge)
![Assertion](https://img.shields.io/badge/Assertion-ea580c?style=for-the-badge)
![Signature](https://img.shields.io/badge/Signature-db2777?style=for-the-badge)
![Subject](https://img.shields.io/badge/Subject-0891b2?style=for-the-badge)
![Conditions](https://img.shields.io/badge/Conditions-ca8a04?style=for-the-badge)
![AttributeStatement](https://img.shields.io/badge/AttributeStatement-dc2626?style=for-the-badge)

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

![Request envelope opening](https://img.shields.io/badge/Request_envelope_(opening)-2563eb?style=for-the-badge)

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

![Issuer who is asking](https://img.shields.io/badge/Issuer_--_who_is_asking-7c3aed?style=for-the-badge)

```xml
  <saml:Issuer xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion">
    https://app.contoso.com/metadata
  </saml:Issuer>
```

> Your app's identity (the Entity ID). Entra uses it to find which Enterprise Application this request belongs to. It must match the **Identifier** configured in Entra.

![NameIDPolicy](https://img.shields.io/badge/NameIDPolicy_--_how_to_call_the_user-16a34a?style=for-the-badge)

```xml
  <samlp:NameIDPolicy
      Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress"
      AllowCreate="true"/>
```

> Asks Entra to identify the user by **email address**. `AllowCreate="true"` means Entra may create a new identifier if needed.

![Request envelope closing](https://img.shields.io/badge/Request_envelope_(closing)-2563eb?style=for-the-badge)

```xml
</samlp:AuthnRequest>
```

> Closes the wrapper. End of the request.

---

# 2️⃣ The Response: Entra answers "here is who this user is"

![Response envelope opening](https://img.shields.io/badge/Response_envelope_(opening)-2563eb?style=for-the-badge)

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

![Issuer who is answering](https://img.shields.io/badge/Issuer_--_who_is_answering-7c3aed?style=for-the-badge)

```xml
  <Issuer>https://sts.windows.net/{tenant-id}/</Issuer>
```

> The identity provider, here your Entra tenant. Your app should check it matches the Entra Identifier it trusts.

![Status did it work](https://img.shields.io/badge/Status_--_did_it_work%3F-16a34a?style=for-the-badge)

```xml
  <samlp:Status>
    <samlp:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success"/>
  </samlp:Status>
```

> The result of the login. `Success` means the user authenticated. Anything else means failure, so do **not** log the user in.

![Assertion opening](https://img.shields.io/badge/Assertion_(opening)_--_the_actual_proof-ea580c?style=for-the-badge)

```xml
  <Assertion ID="_x9y8z7" IssueInstant="2026-11-12T10:00:18Z" Version="2.0">
```

> The core of SAML. The assertion is the "ID card" Entra issues about the user. Everything from here to the closing `</Assertion>` is the trusted statement. It has its own ID, which the signature below points to.

![Issuer inside assertion](https://img.shields.io/badge/Issuer_(inside_assertion)-7c3aed?style=for-the-badge)

```xml
    <Issuer>https://sts.windows.net/{tenant-id}/</Issuer>
```

> Repeats who issued the assertion itself.

![Signature](https://img.shields.io/badge/Signature_--_the_tamper--proof_seal-db2777?style=for-the-badge)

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

![Subject who is this about](https://img.shields.io/badge/Subject_--_who_is_this_about-0891b2?style=for-the-badge)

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

![Conditions](https://img.shields.io/badge/Conditions_--_when_and_for_whom_it_is_valid-ca8a04?style=for-the-badge)

```xml
    <Conditions NotBefore="2026-11-12T09:55:18Z"
                NotOnOrAfter="2026-11-12T11:00:18Z">
      <AudienceRestriction>
        <Audience>https://app.contoso.com/metadata</Audience>
      </AudienceRestriction>
    </Conditions>
```

> The assertion is only valid between `NotBefore` and `NotOnOrAfter` (a time window). `Audience` says it is meant only for your app. Your app must reject it if the time is outside the window or the audience is not its own Entity ID.

![AttributeStatement](https://img.shields.io/badge/AttributeStatement_--_the_user's_details_(claims)-dc2626?style=for-the-badge)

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

![AuthnStatement](https://img.shields.io/badge/AuthnStatement_--_how_and_when_they_logged_in-16a34a?style=for-the-badge)

```xml
    <AuthnStatement AuthnInstant="2026-11-12T10:00:16Z" SessionIndex="_x9y8z7">
      <AuthnContext>
        <AuthnContextClassRef>urn:oasis:names:tc:SAML:2.0:ac:classes:Password</AuthnContextClassRef>
      </AuthnContext>
    </AuthnStatement>
```

> `AuthnInstant` is the exact time the user signed in. `AuthnContext` says the method was a **password**. `SessionIndex` identifies this login session, which is useful for single logout.

![Assertion closing](https://img.shields.io/badge/Assertion_(closing)-ea580c?style=for-the-badge)

```xml
  </Assertion>
```

> End of the assertion.

![Response envelope closing](https://img.shields.io/badge/Response_envelope_(closing)-2563eb?style=for-the-badge)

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




### SAML Request 
```
<samlp:AuthnRequest
    xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    ID="_a1b2c3"
    Version="2.0"
    IssueInstant="2026-11-12T10:00:00Z"
    Destination="https://login.microsoftonline.com/{tenant-id}/saml2"
    AssertionConsumerServiceURL="https://app.contoso.com/saml/acs">

  <saml:Issuer xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion">
    https://app.contoso.com/metadata
  </saml:Issuer>

  <samlp:NameIDPolicy
      Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress"
      AllowCreate="true"/>
</samlp:AuthnRequest>


```

### SAML Response 

```
<samlp:Response
    xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    xmlns="urn:oasis:names:tc:SAML:2.0:assertion"
    ID="_r4s5t6"
    Version="2.0"
    IssueInstant="2026-11-12T10:00:18Z"
    Destination="https://app.contoso.com/saml/acs"
    InResponseTo="_a1b2c3">

  <Issuer>https://sts.windows.net/{tenant-id}/</Issuer>

  <samlp:Status>
    <samlp:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success"/>
  </samlp:Status>

  <Assertion ID="_x9y8z7" IssueInstant="2026-11-12T10:00:18Z" Version="2.0">
    <Issuer>https://sts.windows.net/{tenant-id}/</Issuer>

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

    <Conditions NotBefore="2026-11-12T09:55:18Z"
                NotOnOrAfter="2026-11-12T11:00:18Z">
      <AudienceRestriction>
        <Audience>https://app.contoso.com/metadata</Audience>
      </AudienceRestriction>
    </Conditions>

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

    <AuthnStatement AuthnInstant="2026-11-12T10:00:16Z" SessionIndex="_x9y8z7">
      <AuthnContext>
        <AuthnContextClassRef>urn:oasis:names:tc:SAML:2.0:ac:classes:Password</AuthnContextClassRef>
      </AuthnContext>
    </AuthnStatement>
  </Assertion>
</samlp:Response>
```




### What each part means

| Part | Meaning | What the app checks |
|---|---|---|
| `Destination` | Where the response is sent: the app's ACS URL (Reply URL in Entra). | Must match the app's ACS URL. |
| `InResponseTo` | The ID of the `AuthnRequest` that started the login. Not present in IdP-initiated sign-in. | Must match a request the app sent. |
| `Issuer` | Who sent the response: Entra's identifier (Microsoft Entra Identifier). | Must match the trusted IdP. |
| `Status` | Whether the sign-in succeeded. | Must be `Success`. |
| `Assertion` | The signed statement about the user. | Verified before anything inside it is trusted. |
| `ds:Signature` | The IdP's digital signature, with the digest and certificate. | Verified with the IdP's public certificate. |
| `NameID` | The unique user identifier the app matches on. | Matched to a user account. |
| `SubjectConfirmation` | Confirms the assertion was meant for this recipient (bearer method). | `Recipient` must equal the ACS URL, and it must not be expired. |
| `Conditions` | The time window in which the assertion is valid. | Current time must fall inside `NotBefore` and `NotOnOrAfter`. |
| `Audience` | Who the assertion is meant for. | Must equal the app's Entity ID (Identifier in Entra). |
| `AttributeStatement` | The claims: email, first name, last name and so on. | Used for access control and personalization. |
| `AuthnStatement` | When and how the user authenticated. | Used for session handling. |


## Full SAML Authentication Flow

<img width="1344" height="896" alt="Browser" src="https://github.com/user-attachments/assets/e504f149-fdf6-4a82-a7a8-c34cf796b613" />


## SAML SSO Setup: SAML Toolkit + Microsoft Entra ID

 
A simple step-by-step guide to configuring SAML single sign-on between Microsoft Entra ID and the SAML Toolkit app.
 
## Links
 
- SAML Toolkit app: https://samltoolkit.azurewebsites.net/
- Microsoft tutorial: https://learn.microsoft.com/en-us/entra/identity/saas-apps/saml-toolkit-tutorial
 
## Prerequisites
 
- A Microsoft Entra ID tenant
- An account with at least the **Cloud Application Administrator** role
- A test user in Entra ID
 
---
 
## Part A: Add the SAML Toolkit app in Microsoft Entra ID
 
### Step 1: Open Enterprise applications
 
1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a **Cloud Application Administrator**.
2. Go to **Entra ID**, then **Enterprise apps**.
 
### Step 2: Add the app from the gallery
 
1. Click **New application**.
2. In the search box, type **SAML Toolkit**.
3. Select **SAML Toolkit for Microsoft Entra ID** from the results.
4. Give it a name if you want, then click **Create**.
 
### Step 3: Assign your user
 
1. Open the new app, then go to **Users and groups**.
2. Click **Add user/group**, select your test user, then click **Assign**.
 
### Step 4: Open the SAML settings
 
1. In the app, go to **Single sign-on**.
2. Select **SAML** as the method.
3. Keep this page open. You will copy values from it in Part B.
 
---
 
## Part B: Configure the SAML Toolkit website
 
### Step 5: Create a user in the SAML Toolkit website
 
1. Go to https://samltoolkit.azurewebsites.net/
2. Register a new account.
3. Use the **same email/UPN as your Entra ID user** (it must match exactly).
 
### Step 6: Create a SAML configuration in the SAML Toolkit
 
In the toolkit, click **Create** to add a new SAML configuration. Paste in these **4 values from Entra ID**:
 
| Field in SAML Toolkit | Where it comes from in Entra ID |
|---|---|
| **Login URL** | Entra ID app, Set up section |
| **Microsoft Entra Identifier** | Entra ID app, Set up section |
| **Logout URL** | Entra ID app, Set up section |
| **Certificate (Base64 / RAW)** | Entra ID app, SAML Signing Certificate, download **Certificate (Base64)** |
 
### Step 7: Copy the 3 values the toolkit gives back
 
After saving, the toolkit generates values specific to your configuration:
 
1. **SP-Initiated Login URL** (Sign-on URL)
2. **ACS URL** (Reply URL / Assertion Consumer Service)
3. **Entity ID** (Identifier)
 
---
 
## Part C: Finish the configuration in Entra ID
 
### Step 8: Paste the toolkit values into the Entra ID app
 
Back in **Single sign-on**, then **SAML**, then **Basic SAML Configuration**, click **Edit** and enter:
 
| Toolkit value | Entra ID field |
|---|---|
| **Entity ID** | Identifier (Entity ID) |
| **ACS URL** | Reply URL (Assertion Consumer Service URL) |
| **SP-Initiated Login URL** | Sign-on URL |
 
Click **Save**.
 
### Step 9: Test
 
1. Click **Test** under Single sign-on, or use the SP-initiated login URL.
2. Sign in with your Entra ID account. You should land in the SAML Toolkit app logged in.

 
> [!TIP]
> Every test option here runs **SP-initiated**, because a **Sign on URL** is set.
 
> [!IMPORTANT]
> The tutorial doesn't describe the **Attributes & Claims** step, so the default claims are used.
 
---

## Other settings you must know
- Properties > Assignment required? If Yes, only assigned users and groups can sign in; others get AADSTS50105. If No, any user in the tenant can sign in.
- Properties > User access URL: the link for IdP-initiated sign-in (what My Apps uses).
- Conditional Access: apply MFA, device or location rules to this app (this is where security teams get real value).
- Gallery apps: use the configuration guide link for app-side steps. Each app is a little different.
- You can update SSO values later (e.g. a new Reply URL); changing them on one side only breaks login.

 
## Certificates and Security

Entra signs the assertion with a private key (stays inside Entra). The app checks the signature with the matching public certificate (which you gave to the app). If the signature is wrong or the certificate is not the one the app expects, the app rejects the login.

### SAML Cert and Security 

**Trust, verify, and keep access secure.**
 
SAML uses digital certificates to sign assertions and make sure they come from a trusted source and have not been tampered with.
 
---
 
## 1. The IdP signs the assertion with its PRIVATE key
 
- **Identity Provider (IdP):** Microsoft Entra ID
1. The user signs in.
2. Entra creates a SAML assertion and signs it with the IdP **private key**.
3. The private key stays in Entra and is never shared.
 
---
 
## 2. Certificate lifecycle (default: 3 years)
 
SAML signing certificates in Microsoft Entra ID are valid for **3 years** by default.
 
| Time | Event |
|---|---|
| Day 0 | Certificate created |
| 60 days before expiry | Email reminder |
| 30 days before expiry | Email reminder |
| 7 days before expiry | Email reminder |
| Day 1095 | Certificate expires |
 
### Rollover steps (before expiry)
 
1. **Create** a new certificate in Entra: *SAML Certificates* > *Edit* > *New Certificate*. Do not activate it yet.
2. **Upload** the new public certificate to the app (the Base64 file or the new metadata). If the app supports two certificates, keep both during the change.
3. **Activate** the new certificate in Entra and click *Save*.
4. **Test** both SP-initiated and IdP-initiated logins right away.
5. **Remove** the old certificate once everything works.
 
---
 
## 3. The app verifies with the PUBLIC certificate
 
- **Service Provider (SP):** the web application
- The app receives the signed assertion.
- It verifies the signature using the **public certificate (.cer file)** uploaded to the app.
 
---
 
## What happens during SAML SSO
 
1. The user signs in to Microsoft Entra.
2. Entra creates and signs a SAML assertion with its private key.
3. The assertion is sent to the app (with user info).
4. The app verifies the signature using the public certificate and grants access.
 
---
 
## Key validation checks (at the app)
 
| Check | What it verifies |
|---|---|
| **Signature** | The assertion is signed by a trusted IdP. |
| **Audience (AudienceRestriction)** | The assertion is meant for your application. |
| **Recipient (SubjectConfirmationData)** | The assertion is sent to your ACS URL. |
| **NotOnOrAfter** | The assertion has not expired. |
| **InResponseTo** (SP-initiated SSO only) | It matches the original request. |
| **Assertion encryption** (optional) | Encrypts the assertion for extra protection. |
 
---
 
## Best practices
 
- Monitor certificate expiry and renew early.
- Test rollover in a non-production environment.
- Keep multiple certificates during rollover (if supported).
- Monitor sign-in and SAML logs for anomalies.
 
---
 
## Remember
 
- The **private key** stays in Microsoft Entra ID. Only the **public certificate (.cer)** is shared with the application.
- **If the certificate expires and is not rolled over, SAML SSO will stop working.**


## Claims and Attributes


## Default claims
 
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
 
## NameID: the most important claim
 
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
 
## Group claims: know the traps
 
- **Object IDs, not names.** By default, Entra sends group **object IDs**, not group names, so you map the IDs to roles in the app. Names are only available in two cases:
 - `sAMAccountName` formats work only for groups **synced from on-premises AD**.
 - **Cloud-only group display names** work only for groups **assigned to the application**.
- **Group limit (overage).** A SAML token can carry at most **150 groups**, and nested groups count. If a user is in more, Entra leaves the group list out and sends a link to Microsoft Graph instead (`http://schemas.microsoft.com/claims/groups.link`).
 - **Fix:** emit only **Groups assigned to the application**.
- **Prefer app roles.** For clean authorization, use **app roles** and a **roles** claim instead of sending all of a user's groups.
 
---
 

## Troubleshooting SAML Request, Response, and SSO

## 1. Ask one question first: where did it break?
 
There are only four places.
 
| Zone | Symptom | Think about |
|---|---|---|
| **A. Before Entra sign-in** | Error page, no Microsoft sign-in | Identifier, Reply URL, request format, binding |
| **B. At Entra sign-in** | Entra shows an AADSTS error after sign-in | User assignment, Conditional Access, tenant, sign-in logs |
| **C. In transit** | Entra OK but the app never gets the response | Reply URL, Sign-on URL, SP-initiated support, binding |
| **D. At the app** | App shows its own error or wrong account | Certificate, time, Audience, NameID, claims |
 
---
 
## 2. Toolbox
 
| Tool | Use it for |
|---|---|
| **Test this application** (Single sign-on page) | Quick test. If it fails, paste the error in *Resolving Errors* and click **Get resolution guidance**. |
| **SAML-tracer** (browser extension) | See the real SAMLRequest and SAMLResponse. Check NameID, Audience, times, and claims. |
| **Entra sign-in logs** | Find the failed attempt by user and app. Read the error code and failure reason. |
| **Your decode script** | Read a captured SAML message offline. |
| **Vendor / app logs** | The app often says exactly which validation failed. |
 
---
 
## 3. The 8-question checklist (use in this order)
 
1. Is the **Identifier (Entity ID)** exactly the same on both sides?
2. Is the **Reply URL** exactly the app's ACS URL (https, path, case)?
3. Is the **user assigned** (directly or via group)?
4. Does the app use the **current certificate**, and is it unexpired?
5. Are the **clocks** in sync?
6. Is the **NameID** value and format what the app expects?
7. Are the **claim names** right (and groups/roles arriving)?
8. Is the **binding / initiation type** supported (SP-initiated vs IdP-initiated)?
 
---
 
## 4. Troubleshooting flow
 
1. **Start SSO** (SP-initiated from the app, or IdP-initiated from My Apps) with SAML-tracer running.
2. **Find the error.** Note the page error, the **AADSTS code**, and the Entra sign-in log entry.
3. **Check the request** (AuthnRequest, SP-initiated only).
4. **Check the response** (the assertion posted to the ACS URL).
5. **Fix the mismatch**, then test again in a new private window.
 
---
 
## 5. Check the SAML request (AuthnRequest)
 
| Check | Should be |
|---|---|
| **Issuer** | Same as **Identifier (Entity ID)** in Entra. |
| **AssertionConsumerServiceURL** | Same as a **Reply URL** in Entra. |
| **Destination** | Entra login URL for your tenant. |
| **NameIDPolicy** | Format the app expects (or let Entra decide). |
 
---
 
## 6. Check the SAML response
 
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
 
---
 
## 7. Common errors and fixes
 
| Error or symptom | Zone | Likely cause | Fix |
|---|---|---|---|
| **AADSTS50011** Reply URL does not match | A | ACS URL sent by the app is not in Entra. | Add the exact URL under **Reply URL**. |
| **AADSTS700016** Application not found | A | Issuer sent by the app does not match the Entra Identifier. | Make both Entity IDs identical. |
| **AADSTS75005** Request not valid SAML | A | Malformed AuthnRequest. | Fix the app's SAML configuration. |
| **AADSTS75008** Unexpected destination | A | Request sent to the wrong Entra endpoint. | Use the correct Login URL for your tenant. |
| **AADSTS50105** User not assigned | B | User or group not assigned to the app. | Add under **Users and groups**. |
| **AADSTS75011** Authentication method mismatch | B | App requests a method the user did not use. | Adjust the app's requested authentication context. |
| **Login loop** | C | Wrong ACS URL, cookies, or session problem. | Check the ACS URL and test in a private window. |
| App says **invalid signature** | D | App has an old or wrong certificate. | Upload the current Base64 certificate or metadata. |
| App says **assertion expired** | D | Clock difference or slow processing. | Sync server time (NTP). |
| User logs in but **gets no access** | D | NameID or claim does not match the app user. | Fix the NameID or claim mapping. |
| **Groups missing** or shown as IDs | D | Groups are sent as object IDs by default. | Use object IDs in the app, or change the group claim. |

## SAML Analysis Demo (Video)




## References and Useful Resources
- [Customize SAML token claims](https://learn.microsoft.com/entra/identity-platform/saml-claims-customization)
- [SAML token claims reference](https://learn.microsoft.com/entra/identity-platform/reference-saml-tokens)
- [Configure group claims for applications](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-fed-group-claims)
- [Claims customization using app roles](https://learn.microsoft.com/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft Entra SSO integration with Microsoft Entra SAML Toolkit](https://learn.microsoft.com/entra/identity/saas-apps/saml-toolkit-tutorial)



--- 

--- 

--- 



<img width="3072" height="2040" alt="image" src="https://github.com/user-attachments/assets/12d5ddf3-d4bf-4e0a-9ec3-7e49ef7778a6" />
---

<img width="1536" height="1024" alt="SAML Certificates and Security" src="https://github.com/user-attachments/assets/5a0e42ad-6ba6-4679-9571-9099e0c46d64" />

---

<img width="1278" height="716" alt="samlpResponse" src="https://github.com/user-attachments/assets/b30abe8a-9086-4b59-812e-40e4406b5eba" />

___

<img width="1536" height="1024" alt="unknown" src="https://github.com/user-attachments/assets/0b93451a-f11b-4ed3-97d2-182d66aae4d4" />


--- 
<img width="1536" height="1024" alt="unknown" src="https://github.com/user-attachments/assets/bdf28bfa-7e0e-408a-9682-35ff2d396f87" />

