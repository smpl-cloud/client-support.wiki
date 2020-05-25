Add smpl-cloud support personnel to your organization/project with the correct permissions.

:information_source: **_These steps should be preceded by a phone call and support contract between SMPL Cloud and your business._**

---

# The Steps

1. Navigate to the top-level organizational unit; either the _Organization_ or, in the case of _Individual_ account, a Project.

2. On this page, click the hamburger menu in the top-left of the page > IAM & Admin.

3. From here, click the **_Add_** button; a window pops-over: **Add members, roles to "ttest.info" organization**

4. Enter smpl-cloud support personnel assigned to your account; for example: 
* **New Member:** `taylorsmith@smpl.sh`
* **Role:** `billing account viewer`
Click Save

A new row has been added for this Organizational member.

NOTE: repeat steps 3 & 4 for each person assigned to your account; EG: `thomas@smpl.sh`.

---

## Adding Remaining Roles

Role assignment is tedious so we've automated it. 

1. Find the script `client-add-smpl-support.sh`

2. Open it and verify the array `smplUsers`. This should only be populated with your assigned support personnel.

3. Run the script: `./client-add-smpl-support.sh 2>&1 | bash | tee /tmp/smpl-users-roles.out`

---

That's it. You've onboarded your support personnel. Please send them an email to let them know these steps finished and you're ready for the next steps.