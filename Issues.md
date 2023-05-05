# Issue #1

[TypeScript Migrate Cypress Tests](https://github.com/freeCodeCamp/freeCodeCamp/pull/46734)

## Description

The issue describes the need to migrate several end-to-end test from Javascript to TypeScript. This will require to change the source code of the tests to use types and also address any issues raised by the compiler and linter. It also makes necessary to change configuration files that expected those tests to be JavaScript files instead of TypeScript.

## Requirements

The pull request must make clear what were the changes on the source code to make the tests work using TypeScript, so the solution will need to split into at least two commits: one which renames the file extensions from .js to .ts and another commit that will effectivelly refactor the files addressing the compiler and linter issues. This way by comparing the changes on each commit the changes become more clear. Errors and warnings raised by the TypeScript compiler or the linter cannot be ignored.

## Source code files

```
The migrated tests are:

1. cypress/e2e/default/learn/challenges/projects.ts
2. cypress/e2e/default/learn/responsive-web-design/show-cert-from-superblock.ts
3. cypress/e2e/default/legacy/redirects/challenges.ts

The modified configuration files are:

1. .github/workflows/e2e-web.yml
2. cypress/tsconfig.json 
```

## Source code fix

The file `projects.ts` required the creation of multiple TypeScript interfaces to allow the compiler to understand the Curriculum data structure. The `show-cert-from-superblock.ts` file required a simple cast of a variable of type unknown to String. The challenges.ts required to fix a variable name that conflicted with a global variable with same name declared on an upper scope.

The commits can be seen here: https://github.com/pmelin/freeCodeCamp/commits/chore/cypress_ts_migration

## Submit fix

Link to Pull Request: [chore(cypress): TS Migration: projects.ts, show-cert-from-superblock.ts and challenges.ts](https://github.com/freeCodeCamp/freeCodeCamp/pull/49635)


# Issue #2

[fix(client): warn user on failed submission for backend project](https://github.com/freeCodeCamp/freeCodeCamp/pull/49991)

## Description

When users finish learning a module, by clinking on "Submit and go to the next challenge" button, users are always redirected to the next challenge, even if the API returns an error.

<img width="623" alt="Screenshot 2023-05-05 at 15 26 51" src="https://user-images.githubusercontent.com/8506910/236486813-d6fb2aed-7604-4e6d-884e-2f97018c4254.png">


## Requirements

When the API returns an error, the application should display an alert informing the error instead of redirecting to the next challenge.

## Source code files

Main file: `client/src/templates/Challenges/redux/completion-epic.js`

Related files:
- `client/src/components/Flash/redux`
- `client/src/utils/standard-error-message`

## Design of the fix

![image](https://user-images.githubusercontent.com/8506910/236489431-c68b46e2-6741-47fd-81e6-5876fee7d6b4.png)

## Source code fix
Change: https://github.com/freeCodeCamp/freeCodeCamp/pull/49991/files
The original code already handles API errors but only acts when there's no error.
The fix uses `createFlashMessage` to display the alert.

```
      return submitter(type, state).pipe(
        concat(of(setIsAdvancing(isNextChallengeInSameSuperBlock))),
        mergeMap(x =>
          canAllowDonationRequest(state, x)
            ? of(x, allowBlockDonationRequests({ superBlock, block }))
            : of(x)
        ),
        tap(res => {
          if (res.type !== submitActionTypes.updateFailed) {
            navigate(pathToNavigateTo);
          } else {
            createFlashMessage(standardErrorMessage);
          }
        }),
        concat(of(closeModal('completion')))
      );
``` 

## Submit fix
Link to Pull Request: [fix(client): prevent navigating on failed submissions](https://github.com/freeCodeCamp/freeCodeCamp/pull/49991)


# Issue #3
[Weird validation for portfolio inputs in the setting page](https://github.com/freeCodeCamp/freeCodeCamp/issues/49132#issuecomment-1476031123)

## Description
The portfolio of a user can have multiple items. When user adds a new empty item and saves another existing item, the new empty item is also saved, bypassing any validation.

<img width="408" alt="Screenshot 2023-05-05 at 15 11 58" src="https://user-images.githubusercontent.com/8506910/236489968-074c7155-04e3-4246-9eb0-bdedc81c3474.png">

## Requirements
Don't save new items when an existing one is saved.

## Source code files
Main file: `client/src/components/settings/portfolio.tsx`

## Design of the fix
Remove the new added portfolio item before saving the entire portfolio.

## Source code fix

The fix removes the new unsaved item before updating the portfolio and then adds it back after the update is completed.
```
  updateItem = (id: string) => {
    const { portfolio, unsavedItemId } = this.state;
    const updatingPortfolio = [...portfolio];

    if (unsavedItemId === id) {
      this.setState({ unsavedItemId: null });
    } else {
      if (unsavedItemId) {
        const unsavedItemIndex = updatingPortfolio.findIndex(
          item => item.id === unsavedItemId
        );
        updatingPortfolio.splice(unsavedItemIndex, 1);
      }
    }
    this.props.updatePortfolio({ portfolio: updatingPortfolio });
  };
```

## Submit fix
Link to Pull Request: [fix(client): Prevent saving invalid portfolio item](https://github.com/freeCodeCamp/freeCodeCamp/pull/50110)