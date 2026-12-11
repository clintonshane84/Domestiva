# Component Methods - Domestic Household Manager (MVP)

Signatures only. Business rules are detailed in Functional Design (per unit). Types are TypeScript-style. Ids are UUID strings; dates are ISO dates in SAST unless stated.

---

## C-AUTH
- `requestMagicLink(email: string): Promise<void>` - always returns void; response is the same for registered and unknown emails (US-01).
- `redeemMagicLink(token: string): Promise<{ accessToken: string; refreshToken: string; userId: string }>` - single use, expires.
- `refresh(refreshToken: string): Promise<{ accessToken: string; refreshToken: string }>` - rotates refresh token.
- `revokeSession(sessionId: string): Promise<void>`

## C-HH
- `createHousehold(userId: string, name: string): Promise<Household>` - creator becomes Manager.
- `getMembership(userId: string, householdId: string): Promise<Membership | null>`
- `changeRole(actorId: string, householdId: string, memberId: string, role: Role): Promise<Membership>` - refuses removing or demoting the last Manager.
- `removeMember(actorId: string, householdId: string, memberId: string): Promise<void>`
- `joinHousehold(userId: string, householdId: string, role: Role): Promise<Membership>` - refuses if the user already belongs to another household.

## C-INV
- `createInvitation(actorId: string, householdId: string, role: Role, expiresInDays: number): Promise<{ link: string; code: string; expiresAt: string }>`
- `acceptInvitation(userId: string, linkOrCode: string): Promise<Membership>`
- `revokeInvitation(actorId: string, invitationId: string): Promise<void>`

## C-ROUTINE
- `createTask(actorId: string, householdId: string, input: TaskInput): Promise<TaskDefinition>` - input includes frequency, scheduling basis, carry-forward, dependencies.
- `updateTask(actorId: string, taskId: string, patch: TaskPatch): Promise<TaskDefinition>` - affects future occurrences only.
- `deactivateTask(actorId: string, taskId: string): Promise<void>`
- `previewTask(input: TaskInput): Promise<TaskPreview>` - generated-task preview (US-07).

## C-CAL
- `getWorkingPattern(workerId: string, weekOf: string): Promise<WorkingPattern>` - applies week and month overrides.
- `setWorkingPattern(actorId: string, workerId: string, pattern: WeeklyPattern): Promise<void>`
- `setOverride(actorId: string, workerId: string, scope: { week: string } | { month: string }, pattern: DayPattern[]): Promise<void>`
- `listHolidays(countryCode: 'ZA', fromDate: string, toDate: string): Promise<Holiday[]>`
- `recordLeave(actorId: string, workerId: string, from: string, to: string): Promise<LeaveRecord>` - triggers rescheduling (C-SCHED).

## C-SCHED
- `generateOccurrences(taskId: string, from: string, to: string): Promise<Occurrence[]>`
- `placeOccurrences(householdId: string, from: string, to: string): Promise<PlacementResult>` - distributes across working days (FR-RS-05).
- `rollForward(): Promise<{ householdsProcessed: number }>` - nightly, extends the 8-week horizon (called by C-JOBS).
- `recalculateForTask(taskId: string): Promise<void>` - called after a task or pattern change.

## C-WORK
- `getToday(workerId: string, date: string): Promise<TodayView>` - grouped by frequency with progress.
- `setStatus(workerId: string, occurrenceId: string, status: OccurrenceStatus, reason?: string): Promise<Occurrence>` - status set is the seven values in D16.
- `getOwnHistory(workerId: string, filter: HistoryFilter): Promise<CompletionRecord[]>`

## C-BLOCK
- `reportBlocked(workerId: string, occurrenceId: string, purchase: { itemName: string; reason: string; confirmed: boolean }): Promise<{ occurrence: Occurrence; blackboardItem?: BlackboardItem }>` - no item when `confirmed` is false.
- `onItemPurchased(itemId: string, actorId: string): Promise<void>` - reopens the linked task to Pending and notifies the worker.

## C-BB
- `addItem(actorId: string, householdId: string, input: { text: string; categoryId: string }): Promise<BlackboardItem>`
- `addCategory(actorId: string, householdId: string, name: string): Promise<Category>` - Manager only.
- `setCompleted(actorId: string, itemId: string, completed: boolean): Promise<BlackboardItem>`
- `markPurchased(actorId: string, itemId: string): Promise<BlackboardItem>` - purchase state is merged, never reverted by sync.
- `listItems(householdId: string, categoryId?: string): Promise<BlackboardItem[]>`

## C-NOTIFY
- `notify(recipientIds: string[], event: NotificationEvent): Promise<void>` - writes records; dispatch is queued.
- `dispatchPush(notificationId: string): Promise<void>` - FCM/APNs for mobile recipients; not called for web-only recipients.
- `listInAppNotices(userId: string): Promise<Notice[]>` - web app.
- `setPreference(userId: string, category: NotificationCategory, enabled: boolean): Promise<void>` - refuses safety categories.

## C-SETUP
- `getWizardState(householdId: string): Promise<WizardState>`
- `saveWizardStep(actorId: string, householdId: string, step: 1 | 2 | 3 | 4 | 5 | 6, data: unknown): Promise<WizardState>`
- `suggestResponsibilities(householdId: string): Promise<TaskTemplate[]>` - based on features.
- `listTemplates(feature?: string): Promise<TaskTemplate[]>`

## C-OVERVIEW
- `getWeeklyOverview(householdId: string, weekOf: string): Promise<WeeklyOverview>` - completed, outstanding, blocked, blackboard count.
- `listExpired(householdId: string, from: string, to: string): Promise<Occurrence[]>`
- `listConflicts(householdId: string): Promise<SyncConflict[]>`

## C-SYNC
- `pushChanges(userId: string, householdId: string, changes: ChangeEnvelope[]): Promise<{ accepted: string[]; conflicts: SyncConflict[] }>`
- `pullChanges(userId: string, householdId: string, cursor: string): Promise<{ changes: ChangeEnvelope[]; nextCursor: string }>`
- `resolveConflict(actorId: string, conflictId: string, choice: 'keepServer' | 'keepClient' | 'custom', value?: unknown): Promise<void>` - Manager only.

## C-AUDIT
- `record(event: { actorId: string; householdId: string; entity: string; entityId: string; action: string; before?: unknown; after?: unknown; at: string }): Promise<void>`

## C-ACCESS
- `requireMember(userId: string, householdId: string, roles?: Role[]): Promise<Membership>` - throws on failure (deny by default).
- `requireOwnership(userId: string, resourceOwnerId: string): void`

## C-JOBS
- `enqueue(job: JobName, payload: unknown, options?: { attempts: number; backoffMs: number }): Promise<string>`
- `schedule(job: JobName, cron: string): Promise<void>`

## C-PLATFORM
- `logger.info(message: string, context: { correlationId: string; userId?: string }): void` - never logs tokens or PII.
- `validate<T>(schema: Schema<T>, input: unknown): T`

## C-M-SYNC (client)
- `enqueueChange(change: ChangeEnvelope): Promise<void>`
- `syncNow(): Promise<{ pushed: number; pulled: number; conflicts: number }>`

## C-M-LOCAL (client)
- `getTodayLocal(workerId: string, date: string): Promise<TodayView>`
- `getPendingCount(): Promise<number>`
