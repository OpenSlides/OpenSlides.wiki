# Aktuelle Schnittstellen vom Client zum Server, ohne Modell create-update-delete

## Agenda-Item

### Update Model:

- /rest/agenda/id/
- fullModel
- put

### Auto numbering:

- /rest/agenda/item/numbering/
- nothing
- post

### addItemToAgenda:

- /rest/agenda/item/

```
{
    collection: string
    id: ModelId
}
```

- post

### removeFromAgenda

- /rest/agenda/item/\${item.id}/
- nothing
- delete

### sortItems

- /rest/agenda/item/sort/
- TreeIdNode[]
- post

## List Of Speakers

### createSpeaker

- /rest/agenda/list-of-speakers/\${listOfSpeakers.id}/manage_speaker

```
{
    user: UserId
}
```

- Post

### deleteSpeaker

- /rest/agenda/list-of-speakers/\${listOfSpeakers.id}/manage_speaker

```
{
    speaker: speakerId? // optional
}
```

- Delete

### deleteSelf

- /rest/agenda/list-of-speakers/\${listOfSpeakers.id}/manage_speaker
- nothing
- Delete

## deleteAllSpeakers

- /rest/agenda/list-of-speakers/\${listOfSpeakers.id}/manage_speaker

```
{
    speaker: speakerId[]
}
```

- Delete

### sortSpeakers

- /rest/agenda/list-of-speakers/\${listOfSpeakers.id}/sort_speakers

```
{
    speaker: speakerId[]
}
```

- Post

### readdLastSpeaker

- /rest/agenda/list-of-speakers/\${listOfSpeakers.id}/readd_last_speaker
- nothing
- Post

### markSpeaker

- /rest/agenda/list-of-speakers/\${listOfSpeakers.id}/manage_speaker

```
{
    user: UserId
    marked: boolean
}
```

- Patch

### stopCurrentSpeaker

- /rest/agenda/list-of-speakers/\${listOfSpeakers.id}/speak
- nothing
- Delete

### startSpeaker

- /rest/agenda/list-of-speakers/\${listOfSpeakers.id}/speak

```
{
    speaker: speakerID
}
```

- Put

## Assignments

### changeCandidate

- /rest/assignments/assignment/\${assignment.id}/candidature_other

```
{
    user: UserId
}
```

- delete & post

### addSelf

- /rest/assignments/assignment/\${assignment.id}/candidature_self
- nothing
- post

### deleteSelf

- /rest/assignments/assignment/\${assignment.id}/candidature_self
- nothing
- delete

### addPoll

- /rest/assignments/assignment/\${assignment.id}/create_poll/
- nothing
- post

### deletePoll

- /rest/assignments/polls/\${poll.id}
- nothing
- delete

### updatePoll

- /rest/assignments/polls/\${poll.id}
- fullModel
- patch

### updateVotes

- /rest/assignments/polls/\${poll.id}

```
{
    assignment_id: originalPoll.assignment_id,
    votes: votes,
    votesabstain: poll.votesabstain || null,
    votescast: poll.votescast || null,
    votesinvalid: poll.votesinvalid || null,
    votesno: poll.votesno || null,
    votesvalid: poll.votesvalid || null
}
```

- put

### markElected

- /rest/assignments/assignment/\${assignment.id}/mark_elected/

```
{
    user: assignmentRelatedUser.user_id
}
```

- post & delete

### sortCandidates

- /rest/assignments/assignment/\${assignment.id}/sort_related_users/

```
{
    related_users: UserId[]
}
```

- post

## Projector

### projectRequest

- /rest/core/projector/\${projector.id}/project/
- requestData // any
- post

### setReferenceProjector

- /rest/core/projector/\${projector_id}/set_reference_projector/
- nothing
- post

### controlView

- /rest/core/projector/\${projector.id}/control_view/

```
{
    action: 'scale' | 'scroll'
    direction: ScrollScaleDirection
    step: number
}
```

- post

## Config

### update

- /rest/${updatedConfig.collectionString}/${updatedConfig.key}/
- fullModel
- put

### bulkUpdate

- /rest/core/config/bulk_update/
- ConfigItem[]
- post

### resetGroups

- /rest/core/config/reset_groups/
- string[] // names of groups
- post

## Mediafiles

### uploadFile

- /rest/mediafiles/mediafile/
- file
- post

### move

- /rest/mediafiles/mediafile/move/

```
{
    ids: MediaFileId[],
    directory_id: directoryId
}
```

- post

### bulkDeleteFiles

- /rest/mediafiles/mediafile/bulk_delete/

```
{
    ids: MedaFileId[]
}
```

- post

## MediaManage

### setAs

- /rest/core/config/\${action}/

```
{
    id: file.id,
    key: (config as ImageConfigObject).key,
    default: (config as FontConfigObject).default,
    value: {
        display_name: config.display_name,
        key: (config as ImageConfigObject).key,
        default: (config as FontConfigObject).default,
        path: path
    }
}
```

- put

## Motion category

### numberMotionsInCategory

- /rest/motions/category/\${category.id}/numbering/
- nothing
- post

### sortMotionsInCategory

- /rest/motions/category/\${category.id}/sort_motions/
- nothing
- post

### sortCategories

- /rest/motions/category/sort_categories/
- TreeIdNode[]
- post

## motion

### setState

- /rest/motions/motion/\${viewMotion.id}/set_state/

```
{
    state: StateId
}
```

- put

### setMultiState

- /rest/motions/motion/manage_multiple_state/

```
{
    motions: {
      id: MotionId
      state: StateId
    }[]
}
```

- post

### setMultiMotionBlock

- /rest/motions/motion/manage_multiple_motion_block/

```
{
    motions: {
      id: MotionId
      motion_block: MotionBlockId
    }[]
}
```

- post

### setMultiCategory

- /rest/motions/motion/manage_multiple_category/

```
{
    motions: {
        id: MotionId,
        category: CategoryId
    }[]
}
```

- post

### setRecommendation

- /rest/motions/motion/\${viewMotion.id}/set_recommendation/

```
{
    recommendation: RecommendationId
}
```

- put

### setCatetory

- /rest/motions/\${viewMotion.id}/

```
{
    category_id: CategoryId
}
```

- patch

### setBlock

- /rest/motions/\${viewMotion.id}/

```
{
    motion_block_id: BlockId
}
```

- patch

### setTag

- /rest/motions/\${viewMotion.id}/

```
{
    tags_id: TagId[]
}
```

- patch

### setSubmitters

- /rest/motions/motion/manage_multiple_submitters/

```
{
    motions: {
        id: viewMotion.id,
        submitters: submitters.map(s => s.id)
    }[]
}
```

- post

### sort motions

- /rest/motions/motion/sort/
- TreeIdNode[]
- post

### support

- /rest/motions/motion/\${viewMotion.id}/support/
- nothing
- post

### unsupport

- /rest/motions/motion/\${viewMotion.id}/support/
- nothing
- delete

### createPoll

- /rest/motions/motion/\${motion.id}/create_poll/
- nothing
- post

### updatePoll

- /rest/motions/motion-poll/\${poll.id}/

```
{
    motion_id: poll.motion_id,
    id: poll.id,
    votescast: poll.votescast,
    votesvalid: poll.votesvalid,
    votesinvalid: poll.votesinvalid,
    votes: {
        Yes: poll.yes,
        No: poll.no,
        Abstain: poll.abstain
    }
}
```

- put

### deletePoll

- /rest/motions/motion-poll/\${poll.id}/
- nothing
- delete

### followRecommendation

- /rest/motions/motion/\${motion.id}/follow_recommendation/
- nothing
- post

## Motion Multiselect

### moveToItem

// This will move all selected motions as children to

- /rest/agenda/item/assign/

```
{
    items: ItemId[],
    parent_id: ItemId
}
```

- post

### setRecommendation

- /rest/motions/motion/manage_multiple_recommendation/

```
{
    motions: {
        id: motionId
        recommendation: number | number[]
    }[]
}
```

- post

### changeSubmitters

- /rest/motions/motion/manage_multiple_submitters/

```
{
    motions: {
      id: MotionId,
      submitters: SubmitterId[]
    }[]
}
```

- post

### changeTags

- /rest/motions/motion/manage_multiple_tags/

```
{
    motions: {
        id: MotionId,
        tags: TagId[]
    }[]
}
- post
```

## motion blocks

- /rest/motions/motion-block/\${motionBlock.id}/follow_recommendations/
- nothing
- post

## motion comment section

### updateComment

- /rest/motions/motion/\${motion.id}/manage_comments/

```
{
    section_id: CommentSectionId,
    comment: string
}
```

- post

### deleteComment

- /rest/motions/motion/\${motion.id}/manage_comments/

```
{
    section_id: CommentSectionId
}
```

- delete

### sortCommentSections

- /rest/motions/motion-comment-section/sort/

```
{
    ids: CommentSectionId[]
}
```

- post

## Users

### resetPassword

- /rest/users/user/\${user.id}/reset_password/

```
{
    password: string
}
```

- post

### bulkResetPasswordsToDefault

- /rest/users/user/bulk_reset_passwords_to_default/

```
{
    user_ids: UserId[]
}
```

- post

### bulkGenerateNewPasswords

- /rest/users/user/bulk_generate_passwords/

```
{
    user_ids: UserId[]
}
```

- post

### bulkCreate

- /rest/users/user/mass_import/

```
{
    users: NewEntry<V>[]
}
```

- post

### bulkDeleteUsers

- /rest/users/user/bulk_delete/

```
{
    user_ids: UserId[]
}
```

- post

### bulkSetState

- /rest/users/user/bulk_set_state/

```
{
    user_ids: UserId[],
    field: 'is_active' | 'is_present' | 'is_committee',
    value: boolean
}
```

- post

### bulkAlterGroups

- /rest/users/user/bulk_alter_groups/

```
{
    user_ids: UserId[],
    action: 'add' | 'remove',
    group_ids: GroupId[]
}
```

- post

### resetPassword

- /rest/users/user/\${user.id}/reset_password/

```
{
    password: password
}
```

- post

### bulkResetPasswordsToDefault

- /rest/users/user/bulk_reset_passwords_to_default/

```
{
    user_ids: UserId[]
}
```

- post

### bulkSendInvitationEmail

- /rest/users/user/mass_invite_email/

```
{
    user_ids: UserId[],
    subject: string,
    message: string
}
```

- post

## Personal Note

- /rest/users/personal-note/create_or_update/
- PersonalNoteRequestData
- post

## Groups

### togglePerm

- /rest/${group.collectionString}/${group.id}/set_permission/

```
{
    perm: string
    set: boolean
}
```

- post
