Organizations
=============

Tickets track communication between individuals, but often your company's real
client is another company (or organization). Customers can be grouped into
organizations to monitor their activity as a whole.

Organization Profiles
---------------------

Use the ticket sidebar to view and manage organization profiles.

.. figure:: /images/extras/organizations/organizations.png
   :alt: Ticket sidebar (organization view)
   :align: center

   Click the 👪 tab in the ticket sidebar to see the organization's profile.

To edit the organization's profile, use the ``Organization`` submenu:

Organization submenu
   .. figure:: /images/extras/organizations/organizations-submenu.png
      :alt: Organization submenu
      :align: center

      Click the ``Organization ▾`` heading to access additional actions.

Organization edit dialog
   .. figure:: /images/extras/organizations/organizations-edit-dialog.png
      :alt: Edit organization dialog
      :align: center
      :scale: 70%

      The edit organization dialog.

Organization Attributes
^^^^^^^^^^^^^^^^^^^^^^^

Ticket sharing
   Decides which users of the organization can see and update the tickets of
   its other members. Members always see and update their own tickets. The
   setting belongs to an agent with admin permissions, the members of the
   organization cannot change it themselves.

   - **None** (default): members see and update their own tickets only. This
     fits organizations that serve as an umbrella only, for example a company
     whose departments handle their tickets independently of each other.
   - **Per role**: members of a selected role see and update all tickets of the
     whole organization. All selected roles form one single group, so a member
     of one role also sees the tickets of the members in the other selected
     roles. The picker offers the customer roles of your Zammad, which your
     administrator creates. A typical use is an organization whose support
     staff works as one team, while the other employees only see their own
     tickets.
   - **Per member**: only the selected members form the group. They see and
     update all tickets of the whole organization. A typical use is a small
     team or a single coordinator, for which roles would be too broad.
   - **Everyone**: every member sees and updates all tickets of the whole
     organization. A typical use is a small company in which everybody answers
     tickets.

   Members who are not part of the group see their own tickets only. The group
   also gets access to the overviews that are reserved for organizations, such
   as **My Organization Tickets**.

VIP
   Like the ticket priority, the VIP state doesn't actually do anything
   out-of-the-box. But admins can set up automation rules based on this value
   or use it as a filter for custom :ref:`overviews <overviews>`. Ask your
   administrator about how you should use this attribute.

Domain based assignment
   When it is enabled, Zammad adds newly created users with an email address of
   the organization's domain to the organization automatically. The setting
   belongs to your administrator and requires the organization's domain, which
   is set in the **Domain** field.

Organization Stats
------------------

With organizations, you can answer questions like:

- "How many tickets has this company had to file in the last 12 months?"
- "How many tickets does this company have open right now?"
- "How old is the oldest open ticket from this company?"

.. figure:: /images/extras/organizations/organizations-stats.png
   :alt: Ticket sidebar (organization view)
   :align: center
   :scale: 75%

   Click the 🏢 button in the ticket sidebar to see a detailed breakdown of the
   organization's stats.
