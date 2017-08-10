# Container

## Overview
The purpose of this package is to standardize data retrieval by key. A container guarantees only a standard interface made for that purpose, and no enumeration, or particular use-case. A container can be used as a base for a map or data object, such as a model or scope context.

## Standards
This package complies with [`dhii/dhii`], which includes and supersedes [PSR-1], [PSR-2], [PSR Naming Conventions] where applicable, those described at [keepachangelog.com], and [SemVer]. This means that it is readable, familiar, structured, clear, reliable.

This package also extends the [PSR-11] standard to make it more useful, and to increase interface segregation and granularity.

## Benefits
There are many classes that allow retrieval of data by key, the most prominent of which is the [PSR-11] standard. There many similar implementations, such as [`Varien\DataObject`], or [`PhpCollection\AbstractMap`]. Such close resemblance prompts for a unified interface.

1. Check for and retrieve data using a familiar approach.
2. Massively increase inter-operability for our data containers.
3. Write more generic, versatile, yet safe, predictable, and [SOLID] code.

### In More Depth
In general, abstraction brings many benefits to the table, some of which are described in the [wiki][1] for [`dhii/wp-i18n`]. The particular benefits of this package is that code which relies on it can start treating all standard-compliant data containers in the same way, which can greatly increase interop. So much so that code which retrieves data by key could be able to work with Symfony models in the same way as Joomla models, and in the same way as Magento models, or any other models, maps, or containers, including DI containers, such as [`dhii/di`] or [`pimple/pimple`]. In fact, it was the container standard targeted for DI containers, [PSR-11] which serves as both the base and the inspiration for this package. It was quickly obvious that this approach is far too useful to be used only for DI containers; and at the same its monolithic nature prevented it from reaching its full potential.

Another benefit is that greater interface segregation can be achieved, allowing simpler implementations targeted for more narrow purposes. This means that vendors do not have to implement a whole model or map logic, which may imply some persistence, sorting, writability etc, just to be able to provide data in a structured and predictable way. Being relieved of the necessity to implement methods which are useless for the current scope, vendors or application authors can achieve their tasks more quickly, reliably, and with less effort.

This wiki mentions segregation and granularity quite a few times. This is because [`Psr\Container\ContainerInterface`] declares both [`get()`] and [`has()`] methods. And it's fair enough to assume that something which can retrieve a value can also check for it; but not the other way around. So, something that only wants to allow checking for a value by key, but not retrieval of that value, has no way to be interoperable and compatible with [PSR-11]. This package solves that problem by declaring [`HasCapableInterface`].

[PSR-1]:                                        http://www.php-fig.org/psr/psr-1/
[PSR-2]:                                        http://www.php-fig.org/psr/psr-2/
[PSR-11]:                                       https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-11-container.md
[SemVer]:                                       http://semver.org/
[PSR Naming Conventions]:                       http://www.php-fig.org/bylaws/psr-naming-conventions/
[keepachangelog.com]:                           http://keepachangelog.com/
[`PhpCollection\AbstractMap`]:                  https://github.com/schmittjoh/php-collection/blob/master/src/PhpCollection/AbstractMap.php#L73
[`Psr\Container\ContainerInterface`]:           https://github.com/php-fig/container/blob/master/src/ContainerInterface.php
[`HasCapableInterface`]:                        https://github.com/Dhii/data-container-interface/blob/release/0.1/src/HasCapableInterface.php
[SOLID]:                                        https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)
[`dhii/wp-i18n`]:                               https://github.com/Dhii/wp-i18n
[`dhii/dhii`]:                                  https://github.com/Dhii/dhii
[`dhii/di`]:                                    https://github.com/Dhii/di

[1]:                                            https://github.com/Dhii/wp-i18n
