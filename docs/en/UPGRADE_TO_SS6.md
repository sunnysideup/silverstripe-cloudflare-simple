# Upgrading `sunnysideup/cloudflare-simple` to Silverstripe CMS 6

## New requirements

⚠️ **BREAKING CHANGE**: Dependency constraints in `composer.json` have changed.

| Package | Before | After |
|---|---|---|
| `silverstripe/framework` | `^5.0` | `^6.0` |
| `silverstripe/admin` | `^2.0` | `^3.0` |

- Upgrade your project to Silverstripe CMS 6 before installing this version. It cannot be installed alongside Silverstripe 5.
- Run `composer update sunnysideup/cloudflare-simple --with-dependencies`.
- Check that any other modules in your project also support framework `^6.0` and admin `^3.0`.

## API / behaviour changes

### `CloudflarePurgeCache`: invalid zone ID now throws

⚠️ **BREAKING CHANGE**: An invalid zone ID no longer triggers `user_error(..., E_USER_ERROR)`. The code now throws `\InvalidArgumentException("Invalid zone ID: ...")`.

- Wrap calls that may receive an unvalidated zone ID in `try/catch (\InvalidArgumentException $e)`.
- Remove any custom error handlers that were written to catch `E_USER_ERROR` from this class.
- Check any flush or build task that calls the purge. An uncaught exception will now abort it. This includes `dev/build?flush=1`, because the class implements `Flushable`.

**🚨 CRITICAL REVIEW REQUIRED: A misconfigured zone ID (for example in environment variables or config) now throws during flush. Confirm that your zone ID is valid in every environment (dev, test, live) before deploying. Otherwise flushes or builds may fail.**

## Review before deploying

**🚨 CRITICAL REVIEW REQUIRED: The upgrade changes only one line of PHP, in `CloudflarePurgeCache`. No other SS6 API changes were made. `docs/en/FINAL_REVIEW.md` states that no incompatibilities were found. Treat that as a self-assessment, not a guarantee. Run the module under SS6 and test cache purging end to end (flush, publish, and manual purge).**

**🚨 RISKY: `composer.json` still has `"minimum-stability": "dev"` with `"prefer-stable": true`. Dev-stability dependencies may be pulled in during the upgrade. Pin or tighten this if you need reproducible builds.**
