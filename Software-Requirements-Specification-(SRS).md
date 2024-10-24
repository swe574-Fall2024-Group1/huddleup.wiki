## 1. Introduction

This document outlines the functional requirements for a community-building platform. The platform supports various user roles and offers features for community creation, content posting, and moderation. It aims to facilitate dynamic engagement while ensuring privacy, moderation, and content control.

## 2. Functional Requirements

The functional requirements for HuddleUp focus on authentication and user management, community management, post and content management, user engagement and analytics, community and user recommendation system, and badge system.

### 2.1 Authentication and User Management

1. **User Registration and Login**  
   - Users shall be able to register using a valid email address and a strong password containing at least 12 characters, including at least one special character (*.-!@?).
   - Users shall be able to log in using their email and password.
   - Users shall be able to reset their password via a password recovery process sent to their registered email address.
   - Users shall be able to create and edit their profile, including setting a display name, avatar, "about me" section, title/profession, birthday, living location, and profile picture.
   - Users shall be able to change their nickname to a unique nickname.
   - Users shall have the option to participate anonymously.

2. **User Roles**  
   - The platform shall support four types of users:
     - **Non-Members/Wanderers**: Can view public content but cannot access private communities.
     - **Members**: Can access and participate in public or private communities, create posts, and comment on posts.
     - **Moderators**: Assigned by community owners to manage posts, comments, templates, and community members.
     - **Owners**: Creators of a community, who manage moderators and community settings, including ownership transfer.

3. **Profile Features**  
   - Users shall be able to follow other users and see their activities on a personal feed.

### 2.2 Community Management

1. **Community Creation and Membership**  
   - Users shall be able to create a new community by providing a unique name, description, and selecting the type (public or private).
   - Users shall be able to join public communities directly.
   - Users shall be able to join private communities based on invitations or by submitting a join request.
   - Community owners shall be able to accept or reject join requests for private communities.
   - Community owners shall be able to transfer ownership to another member.
   - Community owners shall not be allowed to leave the community without transferring ownership.
   - Community owners shall be able to archive communities, instead of deleting them, to preserve user-generated content.
   - The platform's front page shall display a mix of popular, recently active, and newly created communities.

2. **Community Roles and Permissions**  
   - **Owner**: Manages the community, assigns moderators, and transfers ownership. Cannot delete communities but can archive them.
   - **Moderator**: Manages posts, comments, and membership in the community. Can create and edit post templates and invite members.
   - **Members**: Can create posts, comment, and interact within the community.

3. **Community Rules and Moderation**  
   - Community owners and moderators shall be able to publish and edit community rules.
   - Moderators shall be able to dismiss community members (excluding other moderators and owners).
   - Owners shall be able to dismiss moderators.
   - Owners and moderators shall be able to delete posts or comments that violate community rules.
   - Owners and moderators shall be able to ban users who break community rules.

4. **Privacy and Invitations**  
   - Private communities require an invitation or join request for membership.
   - Community owners and moderators shall be able to invite users to join private communities.

### 2.3 Post and Content Management

1. **Post Templates**  
   - Community moderators shall be able to create community specific templates. These templates shall include:
     - **Field Name**: Describes the type of content.
     - **Data Type**: Supports W3C and XSD data types such as text, images, videos, URLs, documents, dates, geolocation, and tags.
     - **Requirement Status**: Indicates whether the field is required or optional.
   - A community specific template shall only be available for the community where it is created.
   - Users shall be able to create posts using a default template or community specific templates.
   - The default template shall include:
     - Required field "Title" (text, max 50 characters).
     - Optional field "Description" (text, max 300 characters).
     - Optional field "Photo" (JPEG, JPG, PNG).
     - Optional field "Location" (geolocation format).

2. **Posting and Interaction**  
   - Users shall be able to create posts using post templates.
   - Posts shall display information such as the creator, timestamp, and upvote/downvote counts.
   - Users shall be able to edit or delete their own posts, with an "edited" label displayed on modified content.
   - Users shall be able to comment on posts, reply to comments, and edit or delete their own comments. Edited comments shall be labeled as "edited."
   - Users shall be able to upvote or downvote posts and comments.

3. **Sorting and Filtering**  
   - Users shall be able to sort posts within a community by most viewed, most commented,or date of publication (default).
   - Users shall be able to view their post history and commented posts in their profile, sorted by date.
   - Users shall be able to search via basic search by giving full or partial name for communities and by giving full or partial title, description, creator or created date for posts.
   - Users shall be able to search via advanced search for posts by selecting the template, and the filling the fields of their choose.

4. **Content Archiving and Reporting**  
   - Communities and posts, which do not include harmful content, shall not be deleted but archived to prevent loss of user-generated content.
   - Offensive or harmful content shall be deleted by moderators following community guidelines.
   - The system shall include a reporting mechanism for users to flag unwanted content to be reviewed by moderators.

### 2.4 User Engagement and Analytics

1. **Activity Feed**  
   - In community page, users shall be able to see the other user activities including creating posts, claiming badge, joining the community.
   - Activity feed shall include how much time passed in a relative format like "2 days ago", "1 minute ago". 
   - Activity feed shall include last 1 week period.

2. **Reporting System**  
   - The platform shall provide reports about usage statistics, including the most crowded communities, the most upvoted and commented posts, and the most active users based on number of posts.

3. **Trending and Popular Content**  
   - The system shall highlight popular communities based on having the highest number of posts in a weekly period.
   - The system shall highlight popular posts based on having the highest number of upvotes or comments.
   - The system shall highlight other communities to the users based on label similarity with the previously followed communities. 
   - Users who do not follow any community or any user shall see both popular communities and low-engaged communities in homepage. Low-engaged communities shall be chosen randomly to avoid "The rich get richer".


### 2.5 Community and User Recommendation System

1. **Community Tagging System**

   - Community owners shall be able to create and manage tags that describe the themes, topics, or activities relevant to their community like "Technology", "Music", "Game".
   - Tags shall be visible on the community profile page and searchable by users.
   - The platform shall allow maximum 10 tags that a community can have.
   - Name of the community tags shall not be editable.

2. **Post Tags and User Profile Updates**
   - Users shall be able to add up to 5 tags when creating a post, describing the content or theme of the post.
   - The post tags shall automatically be added to the profile of the user who created the post.
   - When another user likes or comments on a post, the tags associated with that post shall automatically be added to their profile as well.
   - Users' profiles shall display the combined tags from the communities they follow and the posts they interact with (via likes, comments, or creation), reflecting their areas of interest.
   - Users shall be able to view and search for other users based on the collective tags in their profile.

3. **Community Recommendation System**
   - The platform shall recommend communities to users based on the tags of the communities they currently follow.
   - Community recommendations shall appear on the community discovery page, prioritized by:
     - Common Tags: Communities that share tags with the ones a user follows.
     - Popular and Active Communities: Communities with a high number of members or recent activity, filtered by shared tags.
     - Recently Created Communities: New communities with shared tags shall be highlighted for users who follow similar tags.

4. **User Recommendation System**
   - The platform shall recommend users to follow based on the communities they both follow and the tags associated with their profiles.
   - Users shall be able to see a “Users You May Want to Follow” section, which suggests users with:
     - Shared Community Tags: Other users who follow similar communities based on tags.
     - Mutual Follows: Users followed by people the current user already follows.
     - Top Contributors: Users who have created popular posts or comments in communities with shared tags.
   - Recommendations shall be updated regularly to reflect changes in user behavior (e.g., joining new communities, following new users).

5. **Recommendation Filtering**
   - Users shall be able to filter the community and user recommendations by:
     - Tag Relevance: Displaying only those recommendations that match a specific tag or set of tags.
     - Activity Level: Prioritizing communities and users with higher engagement (e.g., posts, comments, upvotes).
     - Recency: Showing the latest communities or users active within a selected timeframe.

6. **Initial Community Recommendation upon Login**

   - Upon a user’s first login to the platform, the system shall display a branch of community recommendations based on various factors:
     - Popularity: Communities with the highest number of members and posts shall be displayed.
     - Recently Created Communities: New communities that have been added recently shall be highlighted.
     - Trending Communities: Communities with a spike in user activity (e.g., high rate of post creation or interactions in the past week).
     - Diverse Category Exposure: The system shall recommend communities from a diverse set of categories (e.g., Technology, Sports, Art) to encourage exploration.
     - Interest Tags: If the user has previously followed topics of interest (from sign-up or other activity), communities matching these tags shall be prioritized.


### 2.6 Badge System
The platform shall support two types of badges, default badges and community specific badges. Default badges are the badges that the system automatically gives to the members with a certain pre-defined criteria which are common among communities. The community specific badges can be both manual and automatic.

1. **Default Badges**
   - Default badges shall be assigned automatically by the system when a user meets the specific criteria for each badge.
   - Default badges shall include:
     - Template Creator: Automatically assigned when a user creates 5 post templates, each used by over 100 community members.
     - Community Guardian: Automatically assigned when a user helps maintain a respectful and productive community environment through moderation.
     - Milestone Contributor: Automatically assigned when a user reaches 1,000 quality posts in the community.
     - Problem Solver: Automatically assigned when a user provides solutions to over 50 community questions with a 90% helpfulness rate.

2. **Community-Specific Badges**
   
   2.1. Manual Badges
      - Community owners shall be able to create manual badges with a unique name and description.
      - Community owners shall be able to assign these badges to any member of their community as a form of personalized recognition.
      - Manual badges shall be unique to each community and not transferable across communities.

   2.2. Automatic Badges
      - Community owners shall be able to create community-specific automatic badges by defining the following:
        - Badge Name: A unique name for the badge.
        - Description: A short description of what the badge represents.
        - Criteria: The rules or conditions under which the system will automatically assign the badge to members. The criteria shall include:
          - Number of posts
          - Number of comments
          - Number of upvotes
          - Number of locations
      - Once the owner defines the criteria, the system shall automatically track the activities of the members and assign the badge when the conditions are met.
      - Community-specific badges shall only be valid within the community that created them, and they will not appear in other communities.

3. **Badge Display**
   - Users shall be able to view all badges they have earned, both default and community specific badges, on their profile.
   - Each badge shall include its name, description, and the community where it was earned.
   - Badges shall also be visible on a user’s profile when viewed by others, providing social recognition for contributions across different communities.
   - The users shall be able to select top 3 community specific badges that they earned so that these badges can be highlighted near their names in all activities of the user inside the community.

## 3. System Constraints and Limitations
1. **Direct Messaging**
   - The platform shall not provide a direct messaging feature between users.
2. **Content Labeling**
   - Updated posts and comments shall be labeled as "edited" to indicate modifications.
3. **Privacy Considerations**
   - Users shall have the option to participate anonymously.
   - Community owners shall be able to define and update the privacy policy for their communities.


## 4. Summary

This document consolidates the functional requirements for a community-building platform, including features for user authentication, profile management, community creation, content posting, and moderation. It emphasizes community engagement, content control, and user privacy while providing flexibility for different user roles and responsibilities.

---

[SRS for M1 covered parts](https://docs.google.com/document/d/1hnuMbitSzb_vdQ4_ygvQ9weSAMKnsHUE1DyNN3DpwTY/edit?usp=sharing)
