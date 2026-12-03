# CHANGELOG

7.3.0
-----
* Requires PHP ^8.4 and conflicts with `doctrine/orm` <3.4 and `doctrine/doctrine-bundle` <3.0: entities are native lazy objects, there are no proxy classes any more. Doctrine ORM 2 is no longer supported.
* Removed every use of `Doctrine\Common\Util\ClassUtils` in favour of `::class`; `doctrine/common` is no longer needed.

7.2.0
-----
* Compatible with `doctrine/collections` 3.1, still working on 2.6.
* `PersistentRelatedEntitiesCollection` declares the native return types of the collections 3 interfaces; `add()` now returns `void`.
* `PersistentRelatedEntitiesCollection::matching()` accepts orderings as `\SortDirection` cases or as strings, and no longer fails when the criteria has no ordering.

7.1.1
-----
* `JobManager` DQL uses `Job::class` instead of the `JMSJobQueueBundle:Job` alias, which Doctrine ORM 3 removed.
* `JobManager` reads dependency ids with `fetchFirstColumn()` instead of `fetchAll(\PDO::FETCH_COLUMN)`, removed in DBAL 4.
* `ManyToAnyListener` declares column lengths as integers, as DBAL 4 requires.

7.1.0
-----
* Compatible with Doctrine ORM 3 and DBAL 4, still working on ORM 2.20 and DBAL 3.
* Array and scalar parameter types use `ArrayParameterType` and `ParameterType` instead of `Connection::PARAM_*_ARRAY` and `\PDO::PARAM_*`.
* `Statement::execute()` replaced by `executeStatement()` and `EntityManager::transactional()` by `wrapInTransaction()`.
* `SafeObjectType` declares the DBAL 4 method signatures and throws a plain `ConversionException`.
* Removed the `setSQLLogger(null)` call from `RunCommand` and the `detach` cascade from `Job::$retryJobs`.

7.0.0
-----
* Requires Symfony ^7.4 and PHP ^8.2.
* Added the native return types required by Symfony 7 (configuration, commands, extension, event subscribers).
* Serializer and routing attributes are imported from their `Attribute` namespaces.

6.2.3
-----
* Fix usleep int value.

6.2.2
-----
* Fix CleanUpCommand dql queries.

6.2.1
-----
* Removed requiresSQLCommentHint from SafeObjectType since is deprecated.

6.2.0
-----
* Symfony 6.2 compatibility.

6.0.0
-----
- Support Symfony 6.

4.1.5
-----
- Doctrine fetchColumn deprecated.

4.1.4
-----
- Updated JobManager using Types::JSON instead of Type::JSON_ARRAY or hard coded.

4.1.3
-----
- Changed return types to EntityManagerInterface.
- Changed Job $args type to JsonType.

4.1.2
-----
- Fixed README travis link.

4.1.1
-----
- (Deprecated) EntityManager::detach is deprecated; added SYMFONY_DEPRECATIONS_HELPER to handle this deprecations messages.

4.1.0
-----
- (Deprecated) Removed commented property declaring jms_job_safe_object Doctrine Type.
- (Test) Added doctrine.dbal.override_url to _doctrine.yaml_ test file to fix deprecation.

4.0.1
------
- Update Travis build

4.0.0
-----
 - Support Symfony 4 and 5.

Fix deprecation notices

- Remove ContainerAwareCommand dependency
- Update interface and dispatch calls to event manager (deprecated interface used)
- Update references to deprecated @route annotation
-Update references to the doctrine registry (current references break symfony 4 when using up to date doctrine bundle)
- Use doctrine 2
- Remove various deprecated interfaces
- Update Twig extensions (modern classes)
- Change kernel.root_dir to kernel.project_dir
- Update tests to support PHPUnit 7 and up
- Minimal PHP version bumped to 7.3 (needed to avoid version conflicts when using up to date / maintained packages)

Remaining issues:

- The detach method (entity manager) is deprecated and no replacement is available.
